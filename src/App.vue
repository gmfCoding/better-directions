<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, ref, watch } from 'vue'

type TransportMode = 'WALKING' | 'TRANSIT' | 'DRIVING' | 'BICYCLING'
type TransitModeOption = 'ANY' | 'BUS' | 'TRAIN' | 'SUBWAY' | 'TRAM' | 'RAIL'
type DepartureType = 'leave_now' | 'automatic' | 'depart_at' | 'arrive_by' | 'last_available'
interface StopState {
  location: string
  mode: TransportMode
  transitMode: TransitModeOption
  departureType: DepartureType
  departureTime: string
}

interface RouteStopInput {
  id: number
  location: string
  mode: TransportMode
  transitMode: TransitModeOption
  departureType: DepartureType
  departureTime: string
}

interface LegSummary {
  mode: TransportMode
  transitMode: TransitModeOption
  fromAddress: string
  toAddress: string
  distanceText: string
  durationText: string
  departureTimeText: string
  arrivalTimeText: string
  scheduledDepartureText: string | null
  scheduledArrivalText: string | null
  steps: string[]
}

const BASE_MAP_STYLES: google.maps.MapTypeStyle[] = [
  {
    featureType: 'transit',
    stylers: [{ visibility: 'off' }],
  },
  {
    featureType: 'poi.park',
    elementType: 'geometry.stroke',
    stylers: [{ visibility: 'off' }],
  },
]

declare global {
  interface Window {
    google?: typeof google
  }
}

const GOOGLE_MAPS_API_KEY = import.meta.env.VITE_GOOGLE_MAPS_API_KEY as string | undefined
let mapsScriptPromise: Promise<void> | null = null

const DEFAULT_STOP_STATES: StopState[] = [
  {
    location: '',
    mode: 'WALKING',
    transitMode: 'ANY',
    departureType: 'leave_now',
    departureTime: '',
  },
  {
    location: '',
    mode: 'DRIVING',
    transitMode: 'ANY',
    departureType: 'automatic',
    departureTime: '',
  },
]

const mapElement = ref<HTMLElement | null>(null)
const stops = ref<RouteStopInput[]>(loadStopsFromUrl())
let nextStopId = stops.value.reduce((maxStopId, stop) => Math.max(maxStopId, stop.id), 0) + 1

const isLoading = ref(false)
const mapError = ref('')
const routeError = ref('')
const legSummaries = ref<LegSummary[]>([])
const totalDistance = ref('')
const totalDuration = ref('')
const draggingLegId = ref<number | null>(null)
const dropIndex = ref<number | null>(null)

const stopInputElements = new Map<number, HTMLInputElement>()
const autocompleteByStopId = new Map<number, google.maps.places.Autocomplete>()

let map: google.maps.Map | null = null
let directionsService: google.maps.DirectionsService | null = null
let renderers: google.maps.DirectionsRenderer[] = []
let markers: google.maps.Marker[] = []

const hasKey = computed(() => Boolean(GOOGLE_MAPS_API_KEY))

function parseTransitMode(value: string): TransitModeOption {
  if (
    value === 'ANY' ||
    value === 'BUS' ||
    value === 'TRAIN' ||
    value === 'SUBWAY' ||
    value === 'TRAM' ||
    value === 'RAIL'
  ) {
    return value
  }
  return 'ANY'
}

function parseDepartureType(value: string): DepartureType {
  if (
    value === 'leave_now' ||
    value === 'automatic' ||
    value === 'depart_at' ||
    value === 'arrive_by' ||
    value === 'last_available'
  ) {
    return value
  }
  return 'automatic'
}

function toStopInput(stopState: StopState, index: number): RouteStopInput {
  return {
    id: index + 1,
    ...stopState,
  }
}

function normalizeStopState(stopState: StopState, index: number): StopState {
  if (index > 0 && stopState.departureType === 'leave_now') {
    return {
      ...stopState,
      departureType: 'automatic',
    }
  }

  return stopState
}

function createDefaultStops(): RouteStopInput[] {
  return DEFAULT_STOP_STATES.map((stopState, index) => toStopInput(stopState, index))
}

function parseStopState(value: unknown, index: number): StopState | null {
  if (!value || typeof value !== 'object') {
    return null
  }

  const candidate = value as Partial<Record<keyof StopState, unknown>>

  return normalizeStopState(
    {
      location: typeof candidate.location === 'string' ? candidate.location : '',
      mode: parseTransportMode(typeof candidate.mode === 'string' ? candidate.mode : ''),
      transitMode: parseTransitMode(typeof candidate.transitMode === 'string' ? candidate.transitMode : ''),
      departureType: parseDepartureType(typeof candidate.departureType === 'string' ? candidate.departureType : ''),
      departureTime: typeof candidate.departureTime === 'string' ? candidate.departureTime : '',
    },
    index,
  )
}

function loadStopsFromUrl(): RouteStopInput[] {
  if (typeof window === 'undefined') {
    return createDefaultStops()
  }

  const rawStops = new URLSearchParams(window.location.search).get('stops')
  if (!rawStops) {
    return createDefaultStops()
  }

  try {
    const parsed = JSON.parse(rawStops) as unknown
    if (!Array.isArray(parsed)) {
      return createDefaultStops()
    }

    const stopStates = parsed
      .map((stopState, index) => parseStopState(stopState, index))
      .filter((stopState): stopState is StopState => stopState !== null)

    if (stopStates.length < 2) {
      return createDefaultStops()
    }

    return stopStates.map((stopState, index) => toStopInput(stopState, index))
  } catch {
    return createDefaultStops()
  }
}

function syncStopsToUrl() {
  if (typeof window === 'undefined') {
    return
  }

  const url = new URL(window.location.href)
  url.searchParams.set(
    'stops',
    JSON.stringify(
      stops.value.map(({ location, mode, transitMode, departureType, departureTime }, index) =>
        normalizeStopState(
          {
            location,
            mode,
            transitMode,
            departureType,
            departureTime,
          },
          index,
        ),
      ),
    ),
  )
  window.history.replaceState(null, '', url)
}

function parseTransportMode(value: string): TransportMode {
  if (value === 'WALKING' || value === 'TRANSIT' || value === 'DRIVING' || value === 'BICYCLING') {
    return value
  }
  return 'WALKING'
}

function getModeFromPrevious(index: number): TransportMode {
  if (index <= 0) {
    return 'WALKING'
  }
  return stops.value[index - 1]?.mode ?? 'WALKING'
}

function setModeFromPrevious(index: number, value: string) {
  if (index <= 0) {
    return
  }

  const previousStop = stops.value[index - 1]
  if (!previousStop) {
    return
  }

  previousStop.mode = parseTransportMode(value)
}

function addStop(insertAtIndex?: number) {
  const newStop: RouteStopInput = {
    id: nextStopId,
    location: '',
    mode: 'WALKING',
    transitMode: 'ANY',
    departureType: 'automatic',
    departureTime: '',
  }

  const targetIndex =
    typeof insertAtIndex === 'number'
      ? Math.max(0, Math.min(insertAtIndex, stops.value.length))
      : stops.value.length

  stops.value.splice(targetIndex, 0, newStop)
  nextStopId += 1
}

function removeStop(index: number) {
  if (stops.value.length <= 2) {
    return
  }
  stops.value.splice(index, 1)
}

function setStopInputRef(stopId: number, el: HTMLInputElement | null) {
  if (el) {
    stopInputElements.set(stopId, el)
    return
  }

  stopInputElements.delete(stopId)
}

function onDragStart(legId: number, event: DragEvent) {
  draggingLegId.value = legId
  const sourceIndex = stops.value.findIndex((stop) => stop.id === legId)
  dropIndex.value = sourceIndex >= 0 ? sourceIndex : null
  if (event.dataTransfer) {
    event.dataTransfer.effectAllowed = 'move'
    event.dataTransfer.setData('text/plain', String(legId))
  }
}

function onCardDragOver(index: number, event: DragEvent) {
  event.preventDefault()
  const target = event.currentTarget as HTMLElement | null
  if (!target) {
    return
  }

  const rect = target.getBoundingClientRect()
  const isAfter = event.clientY > rect.top + rect.height / 2
  dropIndex.value = isAfter ? index + 1 : index
}

function moveLegToIndex(draggedId: number, targetIndex: number) {
  const sourceIndex = stops.value.findIndex((stop) => stop.id === draggedId)

  if (sourceIndex < 0) {
    return
  }

  const boundedTarget = Math.max(0, Math.min(targetIndex, stops.value.length))
  let insertIndex = boundedTarget
  if (sourceIndex < insertIndex) {
    insertIndex -= 1
  }

  if (sourceIndex === insertIndex) {
    return
  }

  const [moved] = stops.value.splice(sourceIndex, 1)
  stops.value.splice(insertIndex, 0, moved)
}

function onSeparatorDragOver(index: number, event: DragEvent) {
  event.preventDefault()
  dropIndex.value = index
}

function onDrop() {
  if (draggingLegId.value === null) {
    return
  }

  if (dropIndex.value !== null) {
    moveLegToIndex(draggingLegId.value, dropIndex.value)
  }

  draggingLegId.value = null
  dropIndex.value = null
}

function onDragEnd() {
  draggingLegId.value = null
  dropIndex.value = null
}

function stripHtml(value: string): string {
  const parser = new DOMParser()
  return parser.parseFromString(value, 'text/html').body.textContent?.trim() ?? value
}

function syncAutocompleteBindings() {
  if (!window.google?.maps?.places) {
    return
  }

  const activeStopIds = new Set(stops.value.map((stop) => stop.id))

  for (const [stopId, autocomplete] of autocompleteByStopId.entries()) {
    if (!activeStopIds.has(stopId) || !stopInputElements.has(stopId)) {
      window.google.maps.event.clearInstanceListeners(autocomplete)
      autocompleteByStopId.delete(stopId)
    }
  }

  for (const stop of stops.value) {
    const input = stopInputElements.get(stop.id)

    if (!input || autocompleteByStopId.has(stop.id)) {
      continue
    }

    const autocomplete = new window.google.maps.places.Autocomplete(input, {
      fields: ['formatted_address', 'name', 'place_id', 'geometry'],
      types: ['geocode'],
    })

    autocomplete.addListener('place_changed', () => {
      const place = autocomplete.getPlace()
      const selectedText = place.formatted_address || place.name || input.value.trim()
      const target = stops.value.find((s) => s.id === stop.id)

      if (target && selectedText) {
        target.location = selectedText
      }
    })

    autocompleteByStopId.set(stop.id, autocomplete)
  }
}

function loadGoogleMapsApi(): Promise<void> {
  if (window.google?.maps) {
    return Promise.resolve()
  }

  if (!GOOGLE_MAPS_API_KEY) {
    return Promise.reject(new Error('Missing VITE_GOOGLE_MAPS_API_KEY in .env'))
  }

  if (mapsScriptPromise) {
    return mapsScriptPromise
  }

  mapsScriptPromise = new Promise((resolve, reject) => {
    const existing = document.getElementById('google-maps-sdk') as HTMLScriptElement | null

    if (existing) {
      existing.addEventListener('load', () => resolve(), { once: true })
      existing.addEventListener('error', () => reject(new Error('Failed to load Google Maps script')), {
        once: true,
      })
      return
    }

    const script = document.createElement('script')
    script.id = 'google-maps-sdk'
    script.src = `https://maps.googleapis.com/maps/api/js?key=${GOOGLE_MAPS_API_KEY}&libraries=places`
    script.async = true
    script.defer = true
    script.onload = () => resolve()
    script.onerror = () => reject(new Error('Failed to load Google Maps script'))
    document.head.appendChild(script)
  })

  return mapsScriptPromise
}

async function ensureMapReady() {
  await loadGoogleMapsApi()

  if (!window.google?.maps?.places && window.google?.maps?.importLibrary) {
    await window.google.maps.importLibrary('places')
  }

  if (!mapElement.value) {
    throw new Error('Map container is not available')
  }

  if (!map) {
    map = new window.google!.maps.Map(mapElement.value, {
      center: { lat: 51.5072, lng: -0.1276 },
      zoom: 7,
      mapTypeControl: false,
      styles: BASE_MAP_STYLES,
      streetViewControl: false,
      fullscreenControl: false,
    })
  }

  if (!directionsService) {
    directionsService = new window.google!.maps.DirectionsService()
  }
}

function clearRouteVisuals() {
  renderers.forEach((renderer) => renderer.setMap(null))
  markers.forEach((marker) => marker.setMap(null))
  renderers = []
  markers = []
}

function createMarker(position: google.maps.LatLng, label: string) {
  if (!map) {
    return
  }

  const marker = new window.google!.maps.Marker({
    map,
    position,
    label,
  })

  markers.push(marker)
}

function toMeters(value: google.maps.Distance | undefined): number {
  return value?.value ?? 0
}

function toSeconds(value: google.maps.Duration | undefined): number {
  return value?.value ?? 0
}

function formatDistance(meters: number): string {
  if (meters < 1000) {
    return `${Math.round(meters)} m`
  }
  return `${(meters / 1000).toFixed(1)} km`
}

function formatDuration(seconds: number): string {
  const hours = Math.floor(seconds / 3600)
  const mins = Math.round((seconds % 3600) / 60)

  if (hours <= 0) {
    return `${mins} min`
  }
  return `${hours}h ${mins}m`
}

function parseDateTimeLocal(value: string): Date | null {
  if (!value) {
    return null
  }

  const parsed = new Date(value)
  if (Number.isNaN(parsed.getTime())) {
    return null
  }

  return parsed
}

function formatTimeOfDay(value: Date | null): string {
  if (!value) {
    return 'Automatic'
  }

  return new Intl.DateTimeFormat(undefined, {
    hour: 'numeric',
    minute: '2-digit',
  }).format(value)
}

function formatGoogleTransitTime(value: google.maps.Time | undefined): string | null {
  if (!value) {
    return null
  }

  if (typeof value.text === 'string' && value.text.trim()) {
    return value.text
  }

  if (value.value instanceof Date && !Number.isNaN(value.value.getTime())) {
    return formatTimeOfDay(value.value)
  }

  return null
}

function extractTransitSchedule(steps: google.maps.DirectionsStep[]): {
  scheduledDepartureText: string | null
  scheduledArrivalText: string | null
} {
  const transitSteps = steps.filter((step) => Boolean(step.transit))
  if (transitSteps.length === 0) {
    return {
      scheduledDepartureText: null,
      scheduledArrivalText: null,
    }
  }

  const firstTransitStep = transitSteps[0].transit
  const lastTransitStep = transitSteps[transitSteps.length - 1].transit

  return {
    scheduledDepartureText: formatGoogleTransitTime(firstTransitStep?.departure_time),
    scheduledArrivalText: formatGoogleTransitTime(lastTransitStep?.arrival_time),
  }
}

function pickFeasibleTransitSchedule(
  steps: google.maps.DirectionsStep[],
  earliestDeparture: Date | null,
  latestArrival: Date | null,
): { scheduledDepartureText: string | null; scheduledArrivalText: string | null } {
  const transitSteps = steps.filter((step) => Boolean(step.transit))
  if (transitSteps.length === 0) {
    return {
      scheduledDepartureText: null,
      scheduledArrivalText: null,
    }
  }

  const departureCandidate =
    earliestDeparture && !Number.isNaN(earliestDeparture.getTime())
      ? transitSteps.find((step) => {
          const dep = step.transit?.departure_time?.value
          return dep instanceof Date && dep.getTime() >= earliestDeparture.getTime()
        })
      : transitSteps[0]

  const arrivalCandidate =
    latestArrival && !Number.isNaN(latestArrival.getTime())
      ? [...transitSteps]
          .reverse()
          .find((step) => {
            const arr = step.transit?.arrival_time?.value
            return arr instanceof Date && arr.getTime() <= latestArrival.getTime()
          })
      : transitSteps[transitSteps.length - 1]

  const fallback = extractTransitSchedule(steps)

  return {
    scheduledDepartureText:
      formatGoogleTransitTime(departureCandidate?.transit?.departure_time) ??
      (earliestDeparture ? formatTimeOfDay(earliestDeparture) : fallback.scheduledDepartureText),
    scheduledArrivalText:
      formatGoogleTransitTime(arrivalCandidate?.transit?.arrival_time) ??
      (latestArrival ? formatTimeOfDay(latestArrival) : fallback.scheduledArrivalText),
  }
}

async function resolveTransitScheduleForLeg(
  directionsService: google.maps.DirectionsService,
  currentStop: RouteStopInput,
  nextStop: RouteStopInput,
  inferredDeparture: Date | null,
  inferredArrival: Date | null,
): Promise<{ scheduledDepartureText: string | null; scheduledArrivalText: string | null } | null> {
  const request: google.maps.DirectionsRequest = {
    origin: currentStop.location,
    destination: nextStop.location,
    travelMode: window.google!.maps.TravelMode.TRANSIT,
  }

  const transitOptions: google.maps.TransitOptions = {}
  if (currentStop.transitMode !== 'ANY') {
    transitOptions.modes = [window.google!.maps.TransitMode[currentStop.transitMode]]
  }

  // Use inferred chain timing so this leg respects downstream constraints.
  if (inferredArrival) {
    transitOptions.arrivalTime = inferredArrival
  } else if (inferredDeparture) {
    transitOptions.departureTime = inferredDeparture
  } else {
    const departAtFromCurrent =
      currentStop.departureType === 'depart_at' ? parseDateTimeLocal(currentStop.departureTime) : null
    const arriveByFromNext =
      nextStop.departureType === 'arrive_by' ? parseDateTimeLocal(nextStop.departureTime) : null

    if (arriveByFromNext) {
      transitOptions.arrivalTime = arriveByFromNext
    } else if (departAtFromCurrent) {
      transitOptions.departureTime = departAtFromCurrent
    } else if (currentStop.departureType === 'leave_now') {
      transitOptions.departureTime = new Date()
    }
  }

  if (Object.keys(transitOptions).length > 0) {
    request.transitOptions = transitOptions
  }

  const result = await directionsService.route(request)
  const route = result.routes[0]
  const leg = route?.legs?.[0]
  if (!leg) {
    return null
  }

  return pickFeasibleTransitSchedule(leg.steps, inferredDeparture, inferredArrival)
}

function deriveLegTimings(cleanedStops: RouteStopInput[], legDurationsSeconds: number[]): {
  departureTimes: Array<Date | null>
  arrivalTimes: Array<Date | null>
} {
  const legCount = legDurationsSeconds.length
  const departureTimes: Array<Date | null> = Array.from({ length: legCount }, () => null)
  const arrivalTimes: Array<Date | null> = Array.from({ length: legCount }, () => null)
  const hardDepartureTimes: Array<Date | null> = Array.from({ length: legCount }, () => null)
  const hardArrivalTimes: Array<Date | null> = Array.from({ length: legCount }, () => null)

  const hasExplicitTimeAnchor = cleanedStops.some((stop) => {
    if (!stop.departureTime) {
      return false
    }

    if (stop.departureType !== 'depart_at' && stop.departureType !== 'arrive_by') {
      return false
    }

    return parseDateTimeLocal(stop.departureTime) !== null
  })

  for (let stopIndex = 0; stopIndex < cleanedStops.length; stopIndex += 1) {
    const stop = cleanedStops[stopIndex]

    if (stop.departureType === 'depart_at' && stop.departureTime && stopIndex < legCount) {
      const parsed = parseDateTimeLocal(stop.departureTime)
      if (parsed) {
        hardDepartureTimes[stopIndex] = parsed
      }
      continue
    }

    if (stop.departureType === 'arrive_by' && stop.departureTime && stopIndex > 0) {
      const parsed = parseDateTimeLocal(stop.departureTime)
      if (parsed) {
        hardArrivalTimes[stopIndex - 1] = parsed
      }
      continue
    }

    if (stop.departureType === 'leave_now' && !hasExplicitTimeAnchor && stopIndex < legCount) {
      hardDepartureTimes[stopIndex] = new Date()
    }
  }

  for (let pass = 0; pass < legCount * 2; pass += 1) {
    for (let i = 0; i < legCount; i += 1) {
      if (hardDepartureTimes[i]) {
        const hardDeparture = hardDepartureTimes[i]!
        departureTimes[i] = new Date(hardDeparture.getTime())
      }

      if (hardArrivalTimes[i]) {
        const hardArrival = hardArrivalTimes[i]!
        arrivalTimes[i] = new Date(hardArrival.getTime())
      }

      if (departureTimes[i] && !arrivalTimes[i]) {
        const departure = departureTimes[i]!
        arrivalTimes[i] = new Date(departure.getTime() + legDurationsSeconds[i] * 1000)
      }

      if (arrivalTimes[i] && !departureTimes[i]) {
        const arrival = arrivalTimes[i]!
        departureTimes[i] = new Date(arrival.getTime() - legDurationsSeconds[i] * 1000)
      }
    }

    for (let i = 0; i < legCount - 1; i += 1) {
      if (arrivalTimes[i] && !departureTimes[i + 1]) {
        const arrival = arrivalTimes[i]!
        departureTimes[i + 1] = new Date(arrival.getTime())
      }

      if (departureTimes[i + 1] && !arrivalTimes[i]) {
        const nextDeparture = departureTimes[i + 1]!
        arrivalTimes[i] = new Date(nextDeparture.getTime())
      }

      if (departureTimes[i + 1] && !departureTimes[i]) {
        const nextDeparture = departureTimes[i + 1]!
        departureTimes[i] = new Date(nextDeparture.getTime() - legDurationsSeconds[i] * 1000)
      }

      if (arrivalTimes[i] && !arrivalTimes[i + 1]) {
        const arrival = arrivalTimes[i]!
        arrivalTimes[i + 1] = new Date(arrival.getTime() + legDurationsSeconds[i + 1] * 1000)
      }
    }
  }

  return { departureTimes, arrivalTimes }
}

async function calculateRoute() {
  routeError.value = ''
  legSummaries.value = []
  totalDistance.value = ''
  totalDuration.value = ''

  const cleanedStops = stops.value.map((stop) => ({
    ...stop,
    location: stop.location.trim(),
  }))

  if (cleanedStops.length < 2) {
    routeError.value = 'Add at least two location cards to build a route.'
    return
  }

  if (cleanedStops.some((stop) => !stop.location)) {
    routeError.value = 'Fill every location card before planning the route.'
    return
  }

  try {
    isLoading.value = true
    await ensureMapReady()
    clearRouteVisuals()

    const bounds = new window.google!.maps.LatLngBounds()
    const colors = ['#d1495b', '#edae49', '#00798c', '#30638e', '#3e2f5b', '#556b2f']
    let aggregateMeters = 0
    let aggregateSeconds = 0
    const legDurationsSeconds: number[] = []
    const pendingLegSummaries: Omit<LegSummary, 'departureTimeText' | 'arrivalTimeText'>[] = []

    for (let i = 0; i < cleanedStops.length - 1; i += 1) {
      const currentStop = cleanedStops[i]
      const nextStop = cleanedStops[i + 1]
      const request: google.maps.DirectionsRequest = {
        origin: currentStop.location,
        destination: nextStop.location,
        travelMode: window.google!.maps.TravelMode[currentStop.mode],
      }

      if (currentStop.mode === 'TRANSIT') {
        const transitOpts: google.maps.TransitOptions = {}
        if (currentStop.transitMode !== 'ANY') {
          transitOpts.modes = [window.google!.maps.TransitMode[currentStop.transitMode]]
        }

        const departAtFromCurrent =
          currentStop.departureType === 'depart_at' ? parseDateTimeLocal(currentStop.departureTime) : null
        const arriveByFromNext =
          nextStop.departureType === 'arrive_by' ? parseDateTimeLocal(nextStop.departureTime) : null
        const arriveByFromCurrent =
          currentStop.departureType === 'arrive_by' ? parseDateTimeLocal(currentStop.departureTime) : null

        // Prefer destination "arrive by" for this leg, then fallback to origin card timing.
        if (arriveByFromNext) {
          transitOpts.arrivalTime = arriveByFromNext
        } else if (arriveByFromCurrent) {
          transitOpts.arrivalTime = arriveByFromCurrent
        } else if (departAtFromCurrent) {
          transitOpts.departureTime = departAtFromCurrent
        } else if (currentStop.departureType === 'leave_now') {
          transitOpts.departureTime = new Date()
        }

        if (Object.keys(transitOpts).length > 0) {
          request.transitOptions = transitOpts
        }
      } else if (currentStop.mode === 'DRIVING') {
        if (currentStop.departureType === 'depart_at' && currentStop.departureTime) {
          request.drivingOptions = {
            departureTime: new Date(currentStop.departureTime),
            trafficModel: window.google!.maps.TrafficModel.BEST_GUESS,
          }
        }
      }

      const result = await directionsService!.route(request)
      const route = result.routes[0]
      const mainLeg = route.legs[0]
      const transitSchedule = extractTransitSchedule(mainLeg.steps)

      const renderer = new window.google!.maps.DirectionsRenderer({
        map,
        directions: result,
        preserveViewport: i > 0,
        suppressMarkers: true,
        polylineOptions: {
          strokeColor: colors[i % colors.length],
          strokeOpacity: 0.92,
          strokeWeight: 6,
        },
      })

      renderers.push(renderer)

      aggregateMeters += toMeters(mainLeg.distance)
      const legSeconds = toSeconds(mainLeg.duration)
      aggregateSeconds += legSeconds
      legDurationsSeconds.push(legSeconds)

      pendingLegSummaries.push({
        mode: currentStop.mode,
        transitMode: currentStop.transitMode,
        fromAddress: mainLeg.start_address,
        toAddress: mainLeg.end_address,
        distanceText: mainLeg.distance?.text ?? '-',
        durationText: mainLeg.duration?.text ?? '-',
        scheduledDepartureText: currentStop.mode === 'TRANSIT' ? transitSchedule.scheduledDepartureText : null,
        scheduledArrivalText: currentStop.mode === 'TRANSIT' ? transitSchedule.scheduledArrivalText : null,
        steps: mainLeg.steps.map((step) => stripHtml(step.instructions)),
      })

      if (mainLeg.start_location) {
        bounds.extend(mainLeg.start_location)
      }
      if (mainLeg.end_location) {
        bounds.extend(mainLeg.end_location)
      }

      if (i === 0 && mainLeg.start_location) {
        createMarker(mainLeg.start_location, 'S')
      }
      if (mainLeg.end_location) {
        createMarker(mainLeg.end_location, `${i + 1}`)
      }
    }

    const inferredTimes = deriveLegTimings(cleanedStops, legDurationsSeconds)
    const transitScheduleOverrides = new Map<
      number,
      {
        scheduledDepartureText: string | null
        scheduledArrivalText: string | null
      }
    >()

    for (let i = 0; i < pendingLegSummaries.length; i += 1) {
      const summary = pendingLegSummaries[i]
      if (summary.mode !== 'TRANSIT') {
        continue
      }

      const currentStop = cleanedStops[i]
      const nextStop = cleanedStops[i + 1]
      if (!currentStop || !nextStop) {
        continue
      }

      try {
        const resolvedSchedule = await resolveTransitScheduleForLeg(
          directionsService!,
          currentStop,
          nextStop,
          inferredTimes.departureTimes[i],
          inferredTimes.arrivalTimes[i],
        )

        if (resolvedSchedule) {
          transitScheduleOverrides.set(i, resolvedSchedule)
        }
      } catch {
        // Keep fallback schedule from the initial directions result.
      }
    }

    legSummaries.value = pendingLegSummaries.map((summary, index) => {
      const scheduleOverride = transitScheduleOverrides.get(index)

      return {
        ...summary,
        departureTimeText: formatTimeOfDay(inferredTimes.departureTimes[index]),
        arrivalTimeText: formatTimeOfDay(inferredTimes.arrivalTimes[index]),
        scheduledDepartureText: scheduleOverride?.scheduledDepartureText ?? summary.scheduledDepartureText,
        scheduledArrivalText: scheduleOverride?.scheduledArrivalText ?? summary.scheduledArrivalText,
      }
    })

    map!.fitBounds(bounds, 80)
    totalDistance.value = formatDistance(aggregateMeters)
    totalDuration.value = formatDuration(aggregateSeconds)
  } catch (error) {
    routeError.value = error instanceof Error ? error.message : 'Could not calculate this route.'
  } finally {
    isLoading.value = false
  }
}

onMounted(async () => {
  if (!hasKey.value) {
    mapError.value = 'Missing API key. Add VITE_GOOGLE_MAPS_API_KEY to your .env file.'
    return
  }

  try {
    await ensureMapReady()
    await nextTick()
    syncAutocompleteBindings()
  } catch (error) {
    mapError.value = error instanceof Error ? error.message : 'Failed to initialize map.'
  }
})

watch(
  () => stops.value.map((stop) => stop.id).join(','),
  async () => {
    stops.value.forEach((stop, i) => {
      if (i > 0 && stop.departureType === 'leave_now') {
        stop.departureType = 'automatic'
      }
    })

    if (!hasKey.value) {
      return
    }

    try {
      await ensureMapReady()
      await nextTick()
      syncAutocompleteBindings()
    } catch {
      // Keep existing map error handling from initial load only.
    }
  },
)

watch(
  stops,
  () => {
    syncStopsToUrl()
  },
  { deep: true },
)

onBeforeUnmount(() => {
  if (window.google?.maps?.event) {
    for (const autocomplete of autocompleteByStopId.values()) {
      window.google.maps.event.clearInstanceListeners(autocomplete)
    }
  }

  autocompleteByStopId.clear()
  stopInputElements.clear()
})
</script>

<template>
  <div class="layout">
    <aside class="panel">
      <h1>Better Directions</h1>
      <p class="subtitle">Build one journey from location cards. The first card is the start.</p>

      <div class="legs-header">
        <h2>Journey Cards</h2>
        <p class="drag-hint">Drag to reorder. Card 1 is always start.</p>
        <button type="button" class="ghost" @click="addStop()">Add stop</button>
      </div>

      <div class="legs-list">
        <template v-for="(stop, index) in stops" :key="stop.id">
          <div class="separator-row">
            <div
              class="drop-separator"
              :class="{ active: dropIndex === index && draggingLegId !== null }"
              @dragover="onSeparatorDragOver(index, $event)"
              @drop.prevent="onDrop"
            />
            <button type="button" class="separator-add" @click="addStop(index)">+ Add here</button>
          </div>

          <div
            class="leg-card"
            :class="{ dragging: draggingLegId === stop.id }"
            draggable="true"
            @dragstart="onDragStart(stop.id, $event)"
            @dragover="onCardDragOver(index, $event)"
            @drop.prevent="onDrop"
            @dragenter.prevent
            @dragend="onDragEnd"
          >
            <div class="leg-top">
              <div class="leg-title">{{ index === 0 ? 'Start' : `Stop ${index + 1}` }}</div>
              <div class="drag-handle" aria-hidden="true" title="Drag to reorder">::</div>
            </div>

            <label class="field">
              <span>Location</span>
              <input
                :ref="(el) => setStopInputRef(stop.id, el as HTMLInputElement | null)"
                v-model="stop.location"
                type="text"
                :placeholder="index === 0 ? 'Journey start location' : `Where stop ${index + 1} is`"
              />
            </label>

            <label v-if="index > 0" class="field">
              <span>Mode from previous card</span>
              <select :value="getModeFromPrevious(index)" @change="setModeFromPrevious(index, ($event.target as HTMLSelectElement).value)">
                <option value="WALKING">Walk</option>
                <option value="TRANSIT">Transit</option>
                <option value="DRIVING">Drive</option>
                <option value="BICYCLING">Bike</option>
              </select>
            </label>

            <label v-if="index < stops.length - 1" class="field">
              <span>Mode to next card</span>
              <select v-model="stop.mode">
                <option value="WALKING">Walk</option>
                <option value="TRANSIT">Transit</option>
                <option value="DRIVING">Drive</option>
                <option value="BICYCLING">Bike</option>
              </select>
            </label>

            <label v-if="index < stops.length - 1 && stop.mode === 'TRANSIT'" class="field">
              <span>Transit preference</span>
              <select v-model="stop.transitMode">
                <option value="ANY">Any transit</option>
                <option value="TRAIN">Train</option>
                <option value="BUS">Bus</option>
                <option value="SUBWAY">Subway</option>
                <option value="TRAM">Tram</option>
                <option value="RAIL">Rail</option>
              </select>
            </label>

            <p v-else class="leg-note">Final stop (no outbound transport mode needed).</p>

            <label class="field">
              <span>Departure</span>
              <select v-model="stop.departureType">
                <option v-if="index === 0" value="leave_now">Leave now</option>
                <option v-if="index > 0" value="automatic">Automatic</option>
                <option value="depart_at">Depart at</option>
                <option value="arrive_by">Arrive by</option>
                <option value="last_available">Last available</option>
              </select>
            </label>

            <label v-if="stop.departureType === 'depart_at' || stop.departureType === 'arrive_by'" class="field">
              <span>{{ stop.departureType === 'arrive_by' ? 'Arrive by' : 'Depart at' }}</span>
              <input type="datetime-local" v-model="stop.departureTime" />
            </label>

            <button type="button" class="danger" :disabled="stops.length <= 2" @click="removeStop(index)">
              Remove card
            </button>
          </div>
        </template>

        <div class="separator-row">
          <div
            class="drop-separator"
            :class="{ active: dropIndex === stops.length && draggingLegId !== null }"
            @dragover="onSeparatorDragOver(stops.length, $event)"
            @drop.prevent="onDrop"
          />
          <button type="button" class="separator-add" @click="addStop(stops.length)">+ Add here</button>
        </div>
      </div>

      <button type="button" class="primary" :disabled="isLoading" @click="calculateRoute">
        {{ isLoading ? 'Planning...' : 'Plan route' }}
      </button>

      <p v-if="routeError" class="status error">{{ routeError }}</p>
      <p v-if="mapError" class="status error">{{ mapError }}</p>

      <section v-if="legSummaries.length" class="results">
        <h2>Route Summary</h2>
        <p class="totals">Total: {{ totalDistance }} • {{ totalDuration }}</p>

        <article v-for="(summary, index) in legSummaries" :key="index" class="result-card">
          <h3>
            Leg {{ index + 1 }}: {{ summary.mode }}
            <span v-if="summary.mode === 'TRANSIT' && summary.transitMode !== 'ANY'">({{ summary.transitMode }})</span>
          </h3>
          <p>{{ summary.fromAddress }} to {{ summary.toAddress }}</p>
          <p>{{ summary.distanceText }} • {{ summary.durationText }}</p>
          <p>Depart: {{ summary.departureTimeText }} • Arrive: {{ summary.arrivalTimeText }}</p>
          <p
            v-if="
              summary.mode === 'TRANSIT' &&
              (summary.scheduledDepartureText !== null || summary.scheduledArrivalText !== null)
            "
            class="transit-schedule"
          >
            <span>Schedule Depart: {{ summary.scheduledDepartureText ?? '-' }}</span>
            <span>Schedule Arrive: {{ summary.scheduledArrivalText ?? '-' }}</span>
          </p>
          <ol>
            <li v-for="(step, stepIndex) in summary.steps" :key="stepIndex">{{ step }}</li>
          </ol>
        </article>
      </section>
    </aside>

    <main class="map-wrap">
      <div ref="mapElement" class="map" />
    </main>
  </div>
</template>
