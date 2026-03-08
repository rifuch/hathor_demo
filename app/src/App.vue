<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue'
import stateGraphRaw from './data/状態遷移図_ノードエッジ定義.json'

type EntityKind =
  | 'facility'
  | 'onlineBase'
  | 'user'
  | 'reception'
  | 'booth'
  | 'waitingRoom'

type UserType = 'user' | 'non-user'

type ReservationSubjectType = 'user' | 'booth'

type ReservationState = 0 | 1 | 10 | 11 | 12 | 13 | 14 | 20

type SelectedEntity = {
  kind: EntityKind
  id: string
}

type Facility = {
  id: string
  name: string
  createdOrder: number
}

type OnlineBase = {
  id: string
  name: string
  createdOrder: number
}

type User = {
  id: string
  name: string
  type: UserType
  createdOrder: number
  onlineBaseId?: string
}

type Reception = {
  id: string
  facilityId: string
  name: string
  isUndecidedTime: boolean
  createdOrder: number
}

type Booth = {
  id: string
  onlineBaseId: string
  name: string
  createdOrder: number
}

type WaitingRoom = {
  id: string
  onlineBaseId: string
  name: string
  createdOrder: number
}

type ConcreteReservation = {
  id: string
  receptionId: string
  state: ReservationState
  waitingRoomId: string | null
  createdOrder: number
}

type Reservation = {
  id: string
  createdOrder: number
  subjectType: ReservationSubjectType
  subjectUserId: string | null
  subjectBoothId: string | null
  subjectOnlineBaseId: string | null
  concretes: ConcreteReservation[]
  history: Array<{
    id: string
    at: string
    actor: string
    action: string
    target: string
    from: string
    to: string
  }>
}

type ModalKind =
  | 'createFacility'
  | 'createOnlineBase'
  | 'createUser'
  | 'createReception'
  | 'createBooth'
  | 'createWaitingRoom'
  | 'createReservation'
  | 'assignWaitingRoom'

type Actionable = {
  highlightFacilityId: string | null
  highlightOnlineBaseId: string | null
  canFacilityStateChange: boolean
  canOnlineBaseAssignWaiting: boolean
  canOnlineBaseSetReceptionDone: boolean
}

type RelatedCard = {
  key: string
  kind: 'subject' | 'concrete'
  title: string
  subtitle: string
  targetKeys: string[]
  concreteId?: string
}

type RelatedLine = {
  from: string
  to: string
  x1: number
  y1: number
  x2: number
  y2: number
}

type StateDefinition = {
  code: number
  name: string
}

const stateGraph = stateGraphRaw as { stateCodeDefinition: StateDefinition[] }

const stateNameByCode = new Map<number, string>(
  stateGraph.stateCodeDefinition.map((item) => [item.code, item.name]),
)

const facilities = ref<Facility[]>([])
const onlineBases = ref<OnlineBase[]>([])
const users = ref<User[]>([])
const receptions = ref<Reception[]>([])
const booths = ref<Booth[]>([])
const waitingRooms = ref<WaitingRoom[]>([])
const reservations = ref<Reservation[]>([])

const selectedEntity = ref<SelectedEntity | null>(null)
const selectedReservationId = ref<string | null>(null)
const selectedConcreteId = ref<string | null>(null)

const idCounter = reactive({
  facility: 0,
  onlineBase: 0,
  user: 0,
  reception: 0,
  booth: 0,
  waitingRoom: 0,
  reservation: 0,
  concrete: 0,
  history: 0,
})

const modal = reactive({
  open: false,
  kind: null as ModalKind | null,
  title: '',
  parentId: null as string | null,
})

const createForm = reactive({
  name: '',
  isUndecidedTime: false,
  error: '',
})

const reservationForm = reactive({
  mode: 'user' as ReservationSubjectType,
  sourceId: '',
  nonUserName: '',
  rows: [{ receptionId: '' }],
  error: '',
})

const waitingAssignForm = reactive({
  concreteId: '',
  onlineBaseId: '',
  selectedWaitingRoomId: '',
  error: '',
})

const layoutCanvasRef = ref<HTMLElement | null>(null)
const detailElementRefs = new Map<string, HTMLElement>()
const rightElementRefs = new Map<string, HTMLElement>()
const relatedLines = ref<RelatedLine[]>([])
const showRelatedLines = ref(true)
const detailFlashKeys = ref<Set<string>>(new Set())

const detailFlashDurationMs = 700
const detailFlashTimers = new Map<string, ReturnType<typeof setTimeout>>()

const moveAnimationMs = 320
let relatedLineTimer: ReturnType<typeof setTimeout> | null = null
const handleWindowResize = () => {
  scheduleRelatedLinesBuild(false)
}

const reservationOrderAnim = ref(false)

function nextId(kind: keyof typeof idCounter, prefix: string): string {
  idCounter[kind] += 1
  return `${prefix}_${String(idCounter[kind]).padStart(3, '0')}`
}

function nowLabel(): string {
  return new Date().toLocaleString('ja-JP')
}

function stateName(code: ReservationState): string {
  return stateNameByCode.get(code) ?? String(code)
}

function clearModalState(): void {
  modal.open = false
  modal.kind = null
  modal.title = ''
  modal.parentId = null
  createForm.name = ''
  createForm.isUndecidedTime = false
  createForm.error = ''
  reservationForm.mode = 'user'
  reservationForm.sourceId = ''
  reservationForm.nonUserName = ''
  reservationForm.rows = [{ receptionId: '' }]
  reservationForm.error = ''
  waitingAssignForm.concreteId = ''
  waitingAssignForm.onlineBaseId = ''
  waitingAssignForm.selectedWaitingRoomId = ''
  waitingAssignForm.error = ''
}

function openCreateModal(kind: ModalKind, title: string, parentId: string | null = null): void {
  modal.kind = kind
  modal.title = title
  modal.parentId = parentId
  modal.open = true
  createForm.name = ''
  createForm.isUndecidedTime = false
  createForm.error = ''
}

function openReservationModal(mode: ReservationSubjectType, sourceId: string): void {
  modal.kind = 'createReservation'
  modal.title = '新規予約作成'
  modal.parentId = null
  modal.open = true
  reservationForm.mode = mode
  reservationForm.sourceId = sourceId
  reservationForm.nonUserName = ''
  reservationForm.rows = [{ receptionId: '' }]
  reservationForm.error = ''
}

function openAssignWaitingModal(concreteId: string, onlineBaseId: string): void {
  modal.kind = 'assignWaitingRoom'
  modal.title = '時間未定予約待合の割当'
  modal.parentId = null
  modal.open = true
  waitingAssignForm.concreteId = concreteId
  waitingAssignForm.onlineBaseId = onlineBaseId
  waitingAssignForm.selectedWaitingRoomId = ''
  waitingAssignForm.error = ''
}

function normalizeName(input: string): string {
  return input.trim()
}

function isDuplicateName(kind: EntityKind, name: string, parentId: string | null): boolean {
  if (kind === 'facility') {
    return facilities.value.some((item) => item.name === name)
  }
  if (kind === 'onlineBase') {
    return onlineBases.value.some((item) => item.name === name)
  }
  if (kind === 'user') {
    return users.value.filter((item) => item.type === 'user').some((item) => item.name === name)
  }
  if (kind === 'reception' && parentId) {
    return receptions.value.some((item) => item.facilityId === parentId && item.name === name)
  }
  if (kind === 'booth' && parentId) {
    return booths.value.some((item) => item.onlineBaseId === parentId && item.name === name)
  }
  if (kind === 'waitingRoom' && parentId) {
    return waitingRooms.value.some((item) => item.onlineBaseId === parentId && item.name === name)
  }
  return false
}

function submitCreateModal(): void {
  if (!modal.kind) {
    return
  }
  const name = normalizeName(createForm.name)
  if (!name) {
    createForm.error = '名称を入力してください。'
    return
  }
  if (name.length > 40) {
    createForm.error = '名称は40文字以内で入力してください。'
    return
  }

  if (modal.kind === 'createFacility') {
    if (isDuplicateName('facility', name, null)) {
      createForm.error = '同名の施設は追加できません。'
      return
    }
    facilities.value.push({ id: nextId('facility', 'facility'), name, createdOrder: Date.now() })
    clearModalState()
    return
  }

  if (modal.kind === 'createOnlineBase') {
    if (isDuplicateName('onlineBase', name, null)) {
      createForm.error = '同名のオンラインベースは追加できません。'
      return
    }
    onlineBases.value.push({ id: nextId('onlineBase', 'onlineBase'), name, createdOrder: Date.now() })
    clearModalState()
    return
  }

  if (modal.kind === 'createUser') {
    if (isDuplicateName('user', name, null)) {
      createForm.error = '同名の利用者は追加できません。'
      return
    }
    users.value.push({ id: nextId('user', 'user'), name, type: 'user', createdOrder: Date.now() })
    clearModalState()
    return
  }

  if (modal.kind === 'createReception') {
    const facilityId = modal.parentId
    if (!facilityId) {
      createForm.error = '施設が未選択です。'
      return
    }
    if (isDuplicateName('reception', name, facilityId)) {
      createForm.error = '同じ施設に同名の予約受付は追加できません。'
      return
    }
    receptions.value.push({
      id: nextId('reception', 'reception'),
      facilityId,
      name,
      isUndecidedTime: createForm.isUndecidedTime,
      createdOrder: Date.now(),
    })
    clearModalState()
    return
  }

  if (modal.kind === 'createBooth') {
    const onlineBaseId = modal.parentId
    if (!onlineBaseId) {
      createForm.error = 'オンラインベースが未選択です。'
      return
    }
    if (isDuplicateName('booth', name, onlineBaseId)) {
      createForm.error = '同じオンラインベースに同名のブースは追加できません。'
      return
    }
    booths.value.push({
      id: nextId('booth', 'booth'),
      onlineBaseId,
      name,
      createdOrder: Date.now(),
    })
    clearModalState()
    return
  }

  if (modal.kind === 'createWaitingRoom') {
    const onlineBaseId = modal.parentId
    if (!onlineBaseId) {
      createForm.error = 'オンラインベースが未選択です。'
      return
    }
    if (isDuplicateName('waitingRoom', name, onlineBaseId)) {
      createForm.error = '同じオンラインベースに同名の時間未定予約待合は追加できません。'
      return
    }
    waitingRooms.value.push({
      id: nextId('waitingRoom', 'waiting'),
      onlineBaseId,
      name,
      createdOrder: Date.now(),
    })
    clearModalState()
  }
}

function addConcreteRow(): void {
  reservationForm.rows.push({ receptionId: '' })
}

function removeConcreteRow(index: number): void {
  if (reservationForm.rows.length <= 1) {
    return
  }
  reservationForm.rows.splice(index, 1)
}

const reservationCreationEnabledForUsers = computed(() => receptions.value.length > 0)

function canCreateReservationFromBooth(boothId: string): boolean {
  const booth = booths.value.find((item) => item.id === boothId)
  if (!booth) {
    return false
  }
  const hasReception = receptions.value.length > 0
  const hasWaiting = waitingRooms.value.some((item) => item.onlineBaseId === booth.onlineBaseId)
  return hasReception && hasWaiting
}

function submitCreateReservation(): void {
  const mode = reservationForm.mode
  const sourceId = reservationForm.sourceId
  if (!sourceId) {
    reservationForm.error = '予約主体を特定できません。'
    return
  }
  if (reservationForm.rows.length === 0) {
    reservationForm.error = '具体予約を1件以上追加してください。'
    return
  }
  if (reservationForm.rows.some((row) => !row.receptionId)) {
    reservationForm.error = 'すべての具体予約で予約先を選択してください。'
    return
  }

  let subjectUserId: string | null = null
  let subjectBoothId: string | null = null
  let subjectOnlineBaseId: string | null = null

  if (mode === 'user') {
    const user = users.value.find((item) => item.id === sourceId && item.type === 'user')
    if (!user) {
      reservationForm.error = '利用者が見つかりません。'
      return
    }
    subjectUserId = user.id
  } else {
    const booth = booths.value.find((item) => item.id === sourceId)
    if (!booth) {
      reservationForm.error = 'ブースが見つかりません。'
      return
    }
    const nonUserName = normalizeName(reservationForm.nonUserName)
    if (!nonUserName) {
      reservationForm.error = '非ユーザー利用者名を入力してください。'
      return
    }
    const nonUser = {
      id: nextId('user', 'user'),
      name: nonUserName,
      type: 'non-user' as UserType,
      createdOrder: Date.now(),
      onlineBaseId: booth.onlineBaseId,
    }
    users.value.push(nonUser)
    subjectUserId = nonUser.id
    subjectBoothId = booth.id
    subjectOnlineBaseId = booth.onlineBaseId
  }

  const concretes: ConcreteReservation[] = reservationForm.rows.map((row, index) => ({
    id: nextId('concrete', 'concrete'),
    receptionId: row.receptionId,
    state: 0,
    waitingRoomId: null,
    createdOrder: Date.now() + index,
  }))

  const reservation: Reservation = {
    id: nextId('reservation', 'reservation'),
    createdOrder: Date.now(),
    subjectType: mode,
    subjectUserId,
    subjectBoothId,
    subjectOnlineBaseId,
    concretes,
    history: [
      {
        id: nextId('history', 'history'),
        at: nowLabel(),
        actor: mode === 'user' ? '利用者' : 'オンラインベース',
        action: '予約作成',
        target: '予約',
        from: '-',
        to: '作成済',
      },
    ],
  }

  reservations.value.push(reservation)
  selectedReservationId.value = reservation.id
  selectedConcreteId.value = reservation.concretes[0]?.id ?? null
  reservationOrderAnim.value = true
  clearModalState()
}

function selectedReservation(): Reservation | null {
  return reservations.value.find((item) => item.id === selectedReservationId.value) ?? null
}

function selectedConcrete(): ConcreteReservation | null {
  const reservation = selectedReservation()
  if (!reservation) {
    return null
  }
  return reservation.concretes.find((item) => item.id === selectedConcreteId.value) ?? null
}

function findReception(receptionId: string): Reception | null {
  return receptions.value.find((item) => item.id === receptionId) ?? null
}

function findFacility(facilityId: string): Facility | null {
  return facilities.value.find((item) => item.id === facilityId) ?? null
}

function findOnlineBase(onlineBaseId: string): OnlineBase | null {
  return onlineBases.value.find((item) => item.id === onlineBaseId) ?? null
}

function findWaitingRoom(waitingRoomId: string | null): WaitingRoom | null {
  if (!waitingRoomId) {
    return null
  }
  return waitingRooms.value.find((item) => item.id === waitingRoomId) ?? null
}

function findUser(userId: string | null): User | null {
  if (!userId) {
    return null
  }
  return users.value.find((item) => item.id === userId) ?? null
}

function concreteIsLockedByPrevious(reservation: Reservation, concrete: ConcreteReservation): boolean {
  const index = reservation.concretes.findIndex((item) => item.id === concrete.id)
  if (index <= 0) {
    return false
  }
  const previous = reservation.concretes[index - 1]
  if (!previous) {
    return false
  }
  return !(previous.state === 20 || previous.state === 10)
}

function autoAssignWaitingIfNeeded(reservation: Reservation, concrete: ConcreteReservation): void {
  const reception = findReception(concrete.receptionId)
  if (!reception || !reception.isUndecidedTime) {
    return
  }
  const subject = findUser(reservation.subjectUserId)
  if (!subject || subject.type !== 'non-user') {
    return
  }
  if (concrete.state !== 10 || concrete.waitingRoomId) {
    return
  }
  const onlineBaseId = reservation.subjectOnlineBaseId
  if (!onlineBaseId) {
    return
  }
  const candidates = waitingRooms.value.filter((item) => item.onlineBaseId === onlineBaseId)
  if (candidates.length !== 1) {
    return
  }
  const firstCandidate = candidates[0]
  if (!firstCandidate) {
    return
  }
  concrete.waitingRoomId = firstCandidate.id
  reservation.history.push({
    id: nextId('history', 'history'),
    at: nowLabel(),
    actor: 'システム',
    action: '時間未定予約待合の自動割当',
    target: concrete.id,
    from: '-',
    to: firstCandidate.name,
  })
}

function actionableForSelectedConcrete(): Actionable {
  const reservation = selectedReservation()
  const concrete = selectedConcrete()
  if (!reservation || !concrete) {
    return {
      highlightFacilityId: null,
      highlightOnlineBaseId: null,
      canFacilityStateChange: false,
      canOnlineBaseAssignWaiting: false,
      canOnlineBaseSetReceptionDone: false,
    }
  }

  if (concreteIsLockedByPrevious(reservation, concrete)) {
    return {
      highlightFacilityId: null,
      highlightOnlineBaseId: null,
      canFacilityStateChange: false,
      canOnlineBaseAssignWaiting: false,
      canOnlineBaseSetReceptionDone: false,
    }
  }

  const reception = findReception(concrete.receptionId)
  if (!reception) {
    return {
      highlightFacilityId: null,
      highlightOnlineBaseId: null,
      canFacilityStateChange: false,
      canOnlineBaseAssignWaiting: false,
      canOnlineBaseSetReceptionDone: false,
    }
  }

  if (concrete.state === 20) {
    return {
      highlightFacilityId: null,
      highlightOnlineBaseId: null,
      canFacilityStateChange: false,
      canOnlineBaseAssignWaiting: false,
      canOnlineBaseSetReceptionDone: false,
    }
  }

  const subject = findUser(reservation.subjectUserId)
  const onlineBaseId = reservation.subjectOnlineBaseId
  const isUndecidedFlow = Boolean(reception.isUndecidedTime && subject?.type === 'non-user' && onlineBaseId)

  let highlightFacilityId: string | null = reception.facilityId
  let highlightOnlineBaseId: string | null = null
  let canFacilityStateChange = false
  let canOnlineBaseAssignWaiting = false
  let canOnlineBaseSetReceptionDone = false

  if (concrete.state === 0 || concrete.state === 1 || concrete.state === 10 || concrete.state === 11 || concrete.state === 12) {
    canFacilityStateChange = true
  }

  if (isUndecidedFlow && onlineBaseId) {
    if ([10, 11].includes(concrete.state)) {
      if (!concrete.waitingRoomId) {
        highlightOnlineBaseId = onlineBaseId
        canOnlineBaseAssignWaiting = true
      }
    }

    if (concrete.state === 12) {
      highlightOnlineBaseId = onlineBaseId
      canOnlineBaseAssignWaiting = !concrete.waitingRoomId
      canOnlineBaseSetReceptionDone = true
      canFacilityStateChange = false
    }
  }

  if (concrete.state === 14) {
    canFacilityStateChange = true
  }

  if (concrete.waitingRoomId && concrete.state !== 12) {
    canOnlineBaseAssignWaiting = false
    highlightOnlineBaseId = null
  }

  return {
    highlightFacilityId,
    highlightOnlineBaseId,
    canFacilityStateChange,
    canOnlineBaseAssignWaiting,
    canOnlineBaseSetReceptionDone,
  }
}

const actionable = computed(() => actionableForSelectedConcrete())

type StateActorKind = 'facility' | 'onlineBase'
const stateChangeSelection = reactive<Record<string, string>>({})

function stateChangeKey(kind: StateActorKind, id: string): string {
  return `${kind}_${id}`
}

const selectedConcreteActionHint = computed(() => {
  const reservation = selectedReservation()
  const concrete = selectedConcrete()
  if (!reservation || !concrete) {
    return '予約と具体予約を選択すると、実行可能な操作と制約理由を表示します。'
  }

  if (concreteIsLockedByPrevious(reservation, concrete)) {
    return '直前具体予約が「完了」または「処方箋発行済」になるまで、後続具体予約は操作できません。'
  }

  if (concrete.state === 20) {
    return '完了状態のため、この具体予約に対する追加操作はありません。'
  }

  const hints: string[] = []
  if (actionable.value.canFacilityStateChange) {
    hints.push('施設で状態変更できます')
  }
  if (actionable.value.canOnlineBaseAssignWaiting && !concrete.waitingRoomId) {
    hints.push('オンラインベースで時間未定予約待合を割り当てできます')
  }
  if (actionable.value.canOnlineBaseSetReceptionDone) {
    hints.push('オンラインベースで「受付完了」へ変更できます')
  }

  if (hints.length === 0) {
    return '現在の状態では実行可能な操作がありません。'
  }

  return hints.join(' / ')
})

function nextStatesByRule(concrete: ConcreteReservation): ReservationState[] {
  if (concrete.state === 0) {
    return [1]
  }
  if (concrete.state === 1) {
    return [10, 20]
  }
  if (concrete.state === 10) {
    return [11]
  }
  if (concrete.state === 11) {
    return [12]
  }
  if (concrete.state === 12) {
    return [14]
  }
  if (concrete.state === 14) {
    return [1]
  }
  return []
}

function stateOptionsForActor(kind: StateActorKind, id: string): ReservationState[] {
  const reservation = selectedReservation()
  const concrete = selectedConcrete()
  if (!reservation || !concrete) {
    return []
  }

  if (kind === 'facility') {
    const reception = findReception(concrete.receptionId)
    if (!reception || reception.facilityId !== id) {
      return []
    }
    if (!actionable.value.canFacilityStateChange) {
      return []
    }
    return nextStatesByRule(concrete)
  }

  if (!actionable.value.canOnlineBaseSetReceptionDone) {
    return []
  }
  if (reservation.subjectOnlineBaseId !== id) {
    return []
  }
  return nextStatesByRule(concrete).filter((state) => state === 14)
}

function getStateSelection(kind: StateActorKind, id: string): string {
  const key = stateChangeKey(kind, id)
  const options = stateOptionsForActor(kind, id)
  const current = stateChangeSelection[key]
  if (current && options.some((item) => String(item) === current)) {
    return current
  }
  return options.length > 0 ? String(options[0]) : ''
}

function onStateSelectionChange(kind: StateActorKind, id: string, event: Event): void {
  const element = event.target as HTMLSelectElement | null
  stateChangeSelection[stateChangeKey(kind, id)] = element?.value ?? ''
}

function canApplyStateChange(kind: StateActorKind, id: string): boolean {
  const options = stateOptionsForActor(kind, id)
  const selected = getStateSelection(kind, id)
  return options.some((item) => String(item) === selected)
}

function flashDetailBlocks(keys: string[]): void {
  if (keys.length === 0) {
    return
  }

  const nextSet = new Set(detailFlashKeys.value)
  keys.forEach((key) => {
    const existingTimer = detailFlashTimers.get(key)
    if (existingTimer) {
      clearTimeout(existingTimer)
      detailFlashTimers.delete(key)
    }
    nextSet.delete(key)
  })
  detailFlashKeys.value = nextSet

  requestAnimationFrame(() => {
    const refreshedSet = new Set(detailFlashKeys.value)
    keys.forEach((key) => {
      refreshedSet.add(key)
      const timer = setTimeout(() => {
        detailFlashTimers.delete(key)
        const current = new Set(detailFlashKeys.value)
        current.delete(key)
        detailFlashKeys.value = current
      }, detailFlashDurationMs)
      detailFlashTimers.set(key, timer)
    })
    detailFlashKeys.value = refreshedSet
  })
}

function syncFollowingConcreteState(
  reservation: Reservation,
  changedConcreteId: string,
  toState: ReservationState,
): void {
  const syncedState: ReservationState | null = toState === 10 ? 10 : toState === 20 ? 20 : null
  if (syncedState === null) {
    return
  }

  const orderedConcretes = [...reservation.concretes].sort((a, b) => a.createdOrder - b.createdOrder)
  const index = orderedConcretes.findIndex((item) => item.id === changedConcreteId)
  if (index < 0 || index >= orderedConcretes.length - 1) {
    return
  }

  const following = orderedConcretes[index + 1]
  if (!following || following.state !== 0) {
    return
  }

  const prev = following.state
  following.state = syncedState
  autoAssignWaitingIfNeeded(reservation, following)

  reservation.history.push({
    id: nextId('history', 'history'),
    at: nowLabel(),
    actor: 'システム',
    action: '後続具体予約の状態連動',
    target: following.id,
    from: `${prev}:${stateName(prev)}`,
    to: `${syncedState}:${stateName(syncedState)}`,
  })

  selectedConcreteId.value = following.id
  flashDetailBlocks([`concrete_${following.id}`])
}

function changeConcreteStateByFacilityTo(facilityId: string, targetState: ReservationState): void {
  const reservation = selectedReservation()
  const concrete = selectedConcrete()
  if (!reservation || !concrete) {
    return
  }
  const reception = findReception(concrete.receptionId)
  if (!reception || reception.facilityId !== facilityId) {
    return
  }
  if (!actionable.value.canFacilityStateChange) {
    return
  }

  const nextStates = nextStatesByRule(concrete)
  if (!nextStates.includes(targetState)) {
    return
  }

  const prev = concrete.state
  concrete.state = targetState
  autoAssignWaitingIfNeeded(reservation, concrete)
  syncFollowingConcreteState(reservation, concrete.id, targetState)
  flashDetailBlocks([`concrete_${concrete.id}`])

  reservation.history.push({
    id: nextId('history', 'history'),
    at: nowLabel(),
    actor: findFacility(facilityId)?.name ?? '施設',
    action: '状態変更',
    target: concrete.id,
    from: `${prev}:${stateName(prev)}`,
    to: `${targetState}:${stateName(targetState)}`,
  })
}

const waitingCandidatesForModal = computed(() => {
  if (!waitingAssignForm.onlineBaseId) {
    return []
  }
  return waitingRooms.value.filter((item) => item.onlineBaseId === waitingAssignForm.onlineBaseId)
})

function assignWaitingRoom(): void {
  const reservation = selectedReservation()
  const concrete = selectedConcrete()
  if (!reservation || !concrete) {
    waitingAssignForm.error = '対象の具体予約がありません。'
    return
  }
  if (!waitingAssignForm.selectedWaitingRoomId) {
    waitingAssignForm.error = '時間未定予約待合を選択してください。'
    return
  }
  if (concrete.waitingRoomId) {
    waitingAssignForm.error = 'すでに時間未定予約待合が割り当て済みです。'
    return
  }

  concrete.waitingRoomId = waitingAssignForm.selectedWaitingRoomId
  flashDetailBlocks([`concrete_${concrete.id}`])
  const waiting = findWaitingRoom(waitingAssignForm.selectedWaitingRoomId)
  reservation.history.push({
    id: nextId('history', 'history'),
    at: nowLabel(),
    actor: findOnlineBase(waitingAssignForm.onlineBaseId)?.name ?? 'オンラインベース',
    action: '時間未定予約待合の割当',
    target: concrete.id,
    from: '-',
    to: waiting?.name ?? '-',
  })
  clearModalState()
}

function setReceptionDoneByOnlineBaseTo(onlineBaseId: string, targetState: ReservationState): void {
  const reservation = selectedReservation()
  const concrete = selectedConcrete()
  if (!reservation || !concrete) {
    return
  }
  if (!actionable.value.canOnlineBaseSetReceptionDone) {
    return
  }
  if (reservation.subjectOnlineBaseId !== onlineBaseId) {
    return
  }
  if (targetState !== 14) {
    return
  }

  const prev = concrete.state
  concrete.state = targetState
  flashDetailBlocks([`concrete_${concrete.id}`])
  reservation.history.push({
    id: nextId('history', 'history'),
    at: nowLabel(),
    actor: findOnlineBase(onlineBaseId)?.name ?? 'オンラインベース',
    action: '状態変更',
    target: concrete.id,
    from: `${prev}:${stateName(prev)}`,
    to: `${targetState}:${stateName(targetState)}`,
  })
}

function applyStateChange(kind: StateActorKind, id: string): void {
  if (!canApplyStateChange(kind, id)) {
    return
  }
  const selected = getStateSelection(kind, id)
  if (!selected) {
    return
  }
  const targetState = Number(selected) as ReservationState
  if (kind === 'facility') {
    changeConcreteStateByFacilityTo(id, targetState)
  } else {
    setReceptionDoneByOnlineBaseTo(id, targetState)
  }
}

function applyAutoOrOpenAssignWaiting(onlineBaseId: string): void {
  const reservation = selectedReservation()
  const concrete = selectedConcrete()
  if (!reservation || !concrete) {
    return
  }
  if (concrete.waitingRoomId) {
    return
  }
  const candidates = waitingRooms.value.filter((item) => item.onlineBaseId === onlineBaseId)
  if (candidates.length === 1) {
    const firstCandidate = candidates[0]
    if (!firstCandidate) {
      return
    }
    concrete.waitingRoomId = firstCandidate.id
    flashDetailBlocks([`concrete_${concrete.id}`])
    reservation.history.push({
      id: nextId('history', 'history'),
      at: nowLabel(),
      actor: 'システム',
      action: '時間未定予約待合の自動割当',
      target: concrete.id,
      from: '-',
      to: firstCandidate.name,
    })
    return
  }
  openAssignWaitingModal(concrete.id, onlineBaseId)
}

function selectEntity(kind: EntityKind, id: string): void {
  if (selectedEntity.value?.kind === kind && selectedEntity.value?.id === id) {
    selectedEntity.value = null
    return
  }
  selectedEntity.value = { kind, id }
  reservationOrderAnim.value = true
}

function reservationIsRelated(reservation: Reservation, entity: SelectedEntity): boolean {
  if (entity.kind === 'facility') {
    return reservation.concretes.some((concrete) => {
      const reception = findReception(concrete.receptionId)
      return reception?.facilityId === entity.id
    })
  }
  if (entity.kind === 'onlineBase') {
    if (reservation.subjectOnlineBaseId === entity.id) {
      return true
    }
    return reservation.concretes.some((concrete) => {
      const waiting = findWaitingRoom(concrete.waitingRoomId)
      return waiting?.onlineBaseId === entity.id
    })
  }
  if (entity.kind === 'user') {
    return reservation.subjectUserId === entity.id
  }
  if (entity.kind === 'reception') {
    return reservation.concretes.some((concrete) => concrete.receptionId === entity.id)
  }
  if (entity.kind === 'booth') {
    return reservation.subjectBoothId === entity.id
  }
  if (entity.kind === 'waitingRoom') {
    return reservation.concretes.some((concrete) => concrete.waitingRoomId === entity.id)
  }
  return false
}

const orderedReservations = computed(() => {
  const base = [...reservations.value].sort((a, b) => a.createdOrder - b.createdOrder)
  if (!selectedEntity.value) {
    return base
  }
  const related = base.filter((reservation) => reservationIsRelated(reservation, selectedEntity.value as SelectedEntity))
  const others = base.filter((reservation) => !reservationIsRelated(reservation, selectedEntity.value as SelectedEntity))
  return [...related, ...others]
})

function reservationSubjectLabel(reservation: Reservation): string {
  const user = findUser(reservation.subjectUserId)
  if (!user) {
    return '不明'
  }
  if (user.type === 'non-user') {
    const onlineBase = findOnlineBase(reservation.subjectOnlineBaseId ?? '')
    return `${user.name}（非ユーザー利用者 / ${onlineBase?.name ?? 'オンラインベース不明'}）`
  }
  return `${user.name}（利用者）`
}

function reservationCurrentStateLabel(reservation: Reservation): string {
  const sortedConcretes = [...reservation.concretes].sort((a, b) => a.createdOrder - b.createdOrder)
  const lastConcrete = sortedConcretes[sortedConcretes.length - 1]
  if (!lastConcrete) {
    return '-'
  }
  return `${lastConcrete.state}: ${stateName(lastConcrete.state)}`
}

function selectReservation(reservationId: string): void {
  selectedReservationId.value = reservationId
  const reservation = reservations.value.find((item) => item.id === reservationId)
  selectedConcreteId.value = reservation?.concretes.sort((a, b) => a.createdOrder - b.createdOrder)[0]?.id ?? null
}

const selectedReservationComputed = computed(() => selectedReservation())

watch(
  () => orderedReservations.value.map((item) => item.id),
  () => {
    if (!selectedReservationId.value) {
      return
    }
    const exists = orderedReservations.value.some((reservation) => reservation.id === selectedReservationId.value)
    if (!exists) {
      selectedReservationId.value = null
      selectedConcreteId.value = null
    }
  },
)

const facilitiesWithChildren = computed(() => {
  return [...facilities.value]
    .sort((a, b) => a.createdOrder - b.createdOrder)
    .map((facility) => ({
      ...facility,
      receptions: receptions.value
        .filter((reception) => reception.facilityId === facility.id)
        .sort((a, b) => a.createdOrder - b.createdOrder),
    }))
})

const onlineBasesWithChildren = computed(() => {
  return [...onlineBases.value]
    .sort((a, b) => a.createdOrder - b.createdOrder)
    .map((onlineBase) => ({
      ...onlineBase,
      booths: booths.value
        .filter((booth) => booth.onlineBaseId === onlineBase.id)
        .sort((a, b) => a.createdOrder - b.createdOrder),
      waitingRooms: waitingRooms.value
        .filter((waiting) => waiting.onlineBaseId === onlineBase.id)
        .sort((a, b) => a.createdOrder - b.createdOrder),
    }))
})

const normalUsers = computed(() => users.value.filter((item) => item.type === 'user').sort((a, b) => a.createdOrder - b.createdOrder))

const selectedReservationRelatedCards = computed<RelatedCard[]>(() => {
  const reservation = selectedReservationComputed.value
  if (!reservation) {
    return []
  }

  const subjectLabel = reservationSubjectLabel(reservation)
  const subjectCard: RelatedCard = {
    key: 'subject',
    kind: 'subject',
    title: '予約主体',
    subtitle: subjectLabel,
    targetKeys:
      reservation.subjectType === 'user'
        ? reservation.subjectUserId
          ? [`right_user_${reservation.subjectUserId}`]
          : []
        : reservation.subjectOnlineBaseId
          ? [`right_onlineBase_${reservation.subjectOnlineBaseId}`]
          : [],
  }

  const cards: RelatedCard[] = [subjectCard]

  const concretes = [...reservation.concretes].sort((a, b) => a.createdOrder - b.createdOrder)
  concretes.forEach((concrete, index) => {
    const reception = findReception(concrete.receptionId)
    const waiting = findWaitingRoom(concrete.waitingRoomId)
    cards.push({
      key: `concrete_${concrete.id}`,
      kind: 'concrete',
      title: `具体予約${index + 1}`,
      subtitle: `予約受付: ${reception?.name ?? '予約受付不明'}${waiting ? ` / 時間未定予約待合: ${waiting.name}` : ''}`,
      targetKeys: [
        ...(reception ? [`right_reception_${reception.id}`] : []),
        ...(waiting ? [`right_waitingRoom_${waiting.id}`] : []),
      ],
      concreteId: concrete.id,
    })
  })

  return cards
})

const relatedRightTargetKeySet = computed(() => {
  return new Set(
    selectedReservationRelatedCards.value
      .flatMap((item) => item.targetKeys)
      .filter((item): item is string => Boolean(item)),
  )
})

const relatedReceptionIdSet = computed(() => {
  return new Set(
    [...relatedRightTargetKeySet.value]
      .filter((key) => key.startsWith('right_reception_'))
      .map((key) => key.replace('right_reception_', '')),
  )
})

const subjectTargetKey = computed(() => selectedReservationRelatedCards.value[0]?.targetKeys[0] ?? null)

const relatedFacilityIdSet = computed(() => {
  return new Set(
    receptions.value
      .filter((reception) => relatedReceptionIdSet.value.has(reception.id))
      .map((reception) => reception.facilityId),
  )
})

const rightColumnBlocks = computed(() => {
  const facilityBlocks = facilitiesWithChildren.value.map((facility) => ({
    kind: 'facility' as const,
    id: facility.id,
    createdOrder: facility.createdOrder,
    related: relatedFacilityIdSet.value.has(facility.id),
    entity: {
      ...facility,
      receptions: [...facility.receptions].sort((a, b) => {
        const aScore = relatedReceptionIdSet.value.has(a.id) ? 0 : 1
        const bScore = relatedReceptionIdSet.value.has(b.id) ? 0 : 1
        if (aScore !== bScore) {
          return aScore - bScore
        }
        return a.createdOrder - b.createdOrder
      }),
    },
  }))

  const onlineBaseBlocks = onlineBasesWithChildren.value.map((onlineBase) => ({
    kind: 'onlineBase' as const,
    id: onlineBase.id,
    createdOrder: onlineBase.createdOrder,
    related: relatedRightTargetKeySet.value.has(`right_onlineBase_${onlineBase.id}`),
    entity: onlineBase,
  }))

  const userBlocks = normalUsers.value.map((user) => ({
    kind: 'user' as const,
    id: user.id,
    createdOrder: user.createdOrder,
    related: relatedRightTargetKeySet.value.has(`right_user_${user.id}`),
    entity: user,
  }))

  return [...facilityBlocks, ...onlineBaseBlocks, ...userBlocks].sort((a, b) => {
    const aKey = `right_${a.kind}_${a.id}`
    const bKey = `right_${b.kind}_${b.id}`
    const aPriority = subjectTargetKey.value === aKey ? 0 : a.related ? 1 : 2
    const bPriority = subjectTargetKey.value === bKey ? 0 : b.related ? 1 : 2

    if (aPriority !== bPriority) {
      return aPriority - bPriority
    }
    return a.createdOrder - b.createdOrder
  })
})

function setDetailRef(key: string, element: Element | { $el?: Element } | null): void {
  const rawElement = element && '$el' in element ? (element.$el ?? null) : element
  if (!(rawElement instanceof HTMLElement)) {
    detailElementRefs.delete(key)
    return
  }
  detailElementRefs.set(key, rawElement)
}

function setRightRef(key: string, element: Element | { $el?: Element } | null): void {
  const rawElement = element && '$el' in element ? (element.$el ?? null) : element
  if (!(rawElement instanceof HTMLElement)) {
    rightElementRefs.delete(key)
    return
  }
  rightElementRefs.set(key, rawElement)
}

function buildRelatedLines(): void {
  const container = layoutCanvasRef.value
  if (!container) {
    relatedLines.value = []
    return
  }
  const containerRect = container.getBoundingClientRect()

  relatedLines.value = selectedReservationRelatedCards.value
    .flatMap((line) =>
      line.targetKeys.map((targetKey) => {
        const from = detailElementRefs.get(line.key)
        const to = rightElementRefs.get(targetKey)
        if (!from || !to) {
          return null
        }
        const fromRect = from.getBoundingClientRect()
        const toRect = to.getBoundingClientRect()
        return {
          from: line.key,
          to: targetKey,
          x1: fromRect.right - containerRect.left,
          y1: fromRect.top - containerRect.top + fromRect.height / 2,
          x2: toRect.left - containerRect.left,
          y2: toRect.top - containerRect.top + toRect.height / 2,
        }
      }),
    )
    .filter((item): item is RelatedLine => Boolean(item))
}

function scheduleRelatedLinesBuild(waitForMove: boolean): void {
  if (relatedLineTimer) {
    clearTimeout(relatedLineTimer)
    relatedLineTimer = null
  }

  showRelatedLines.value = false

  const rebuild = async () => {
    await nextTick()
    requestAnimationFrame(() => {
      buildRelatedLines()
      showRelatedLines.value = true
    })
  }

  if (waitForMove) {
    relatedLineTimer = setTimeout(() => {
      relatedLineTimer = null
      void rebuild()
    }, moveAnimationMs)
    return
  }

  void rebuild()
}

const selectedReservationHistory = computed(() => {
  const reservation = selectedReservationComputed.value
  if (!reservation) {
    return []
  }
  return [...reservation.history].sort((a, b) => a.id.localeCompare(b.id))
})

function isCardSelected(kind: EntityKind, id: string): boolean {
  return selectedEntity.value?.kind === kind && selectedEntity.value?.id === id
}

function isReservationHighlighted(reservation: Reservation): boolean {
  if (!selectedEntity.value) {
    return false
  }
  return reservationIsRelated(reservation, selectedEntity.value)
}

function isFacilityHighlighted(facilityId: string): boolean {
  return actionable.value.highlightFacilityId === facilityId
}

function isOnlineBaseHighlighted(onlineBaseId: string): boolean {
  return actionable.value.highlightOnlineBaseId === onlineBaseId
}

function resetAll(): void {
  facilities.value = []
  onlineBases.value = []
  users.value = []
  receptions.value = []
  booths.value = []
  waitingRooms.value = []
  reservations.value = []
  selectedEntity.value = null
  selectedReservationId.value = null
  selectedConcreteId.value = null
  clearModalState()
}

watch(
  () => [
    selectedReservationId.value,
    selectedConcreteId.value,
    selectedReservationRelatedCards.value.map((item) => item.key).join(','),
    facilitiesWithChildren.value.length,
    onlineBasesWithChildren.value.length,
    normalUsers.value.length,
    receptions.value.length,
  ],
  () => {
    scheduleRelatedLinesBuild(true)
  },
)

let resizeObserver: ResizeObserver | null = null
onMounted(() => {
  if (typeof ResizeObserver !== 'undefined' && layoutCanvasRef.value) {
    resizeObserver = new ResizeObserver(() => {
      scheduleRelatedLinesBuild(false)
    })
    resizeObserver.observe(layoutCanvasRef.value)
  }
  window.addEventListener('resize', handleWindowResize)
  scheduleRelatedLinesBuild(false)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', handleWindowResize)
  if (relatedLineTimer) {
    clearTimeout(relatedLineTimer)
    relatedLineTimer = null
  }
  detailFlashTimers.forEach((timer) => clearTimeout(timer))
  detailFlashTimers.clear()
  if (resizeObserver) {
    resizeObserver.disconnect()
  }
})
</script>

<template>
  <div class="app-root">
    <header class="header">
      <h1>予約管理デモ（操作駆動）</h1>
      <button class="ghost-btn" @click="resetAll">初期状態へリセット</button>
    </header>

    <main class="layout" ref="layoutCanvasRef">
      <svg class="cross-line-layer" v-if="showRelatedLines && relatedLines.length > 0">
        <line
          v-for="line in relatedLines"
          :key="`${line.from}_${line.to}`"
          :x1="line.x1"
          :y1="line.y1"
          :x2="line.x2"
          :y2="line.y2"
        />
      </svg>

      <section class="left-column panel">
        <div class="bottom-detail">
          <h2>予約詳細</h2>
          <p v-if="!selectedReservationComputed" class="empty">予約を選択してください</p>
          <div v-else class="detail-body">
            <div class="concrete-selector" v-if="selectedReservationComputed.concretes.length > 1">
              <span>対象具体予約</span>
              <select v-model="selectedConcreteId">
                <option v-for="concrete in [...selectedReservationComputed.concretes].sort((a, b) => a.createdOrder - b.createdOrder)" :key="concrete.id" :value="concrete.id">
                  {{ concrete.id }} / {{ stateName(concrete.state) }}
                </option>
              </select>
            </div>

            <p class="action-hint">{{ selectedConcreteActionHint }}</p>

            <div class="detail-canvas">
              <TransitionGroup name="related-move" tag="div" class="related-grid">
                <article
                  v-for="card in selectedReservationRelatedCards"
                  :key="card.key"
                  :ref="(el) => setDetailRef(card.key, el)"
                  class="mini-card"
                  :class="[
                    card.kind === 'subject' ? 'tone-red' : '',
                    detailFlashKeys.has(card.key) ? 'flash-highlight' : '',
                  ]"
                >
                  <h4>{{ card.title }}</h4>
                  <p>{{ card.subtitle }}</p>
                  <template v-if="card.concreteId">
                    <small>
                      状態:
                      {{
                        stateName(
                          selectedReservationComputed.concretes.find((item) => item.id === card.concreteId)?.state ?? 0,
                        )
                      }}
                    </small>
                  </template>
                </article>
              </TransitionGroup>
            </div>

            <h3>履歴</h3>
            <ul class="history-list">
              <li v-for="item in selectedReservationHistory" :key="item.id">
                <span>{{ item.at }}</span>
                <strong>{{ item.actor }}</strong>
                <span>{{ item.action }} / {{ item.target }} ({{ item.from }} → {{ item.to }})</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="top-list">
          <h2>予約リスト</h2>
          <p v-if="orderedReservations.length === 0" class="empty">予約がまだ作成されていません</p>

          <TransitionGroup name="list-move" tag="ul" class="reservation-list" v-if="orderedReservations.length > 0">
            <li
              v-for="reservation in orderedReservations"
              :key="reservation.id"
              class="reservation-item"
              :class="{
                active: selectedReservationId === reservation.id,
                highlighted: isReservationHighlighted(reservation),
              }"
              @click="selectReservation(reservation.id)"
            >
              <div>
                <strong>{{ reservation.id }}</strong>
                <p>{{ reservationSubjectLabel(reservation) }}</p>
              </div>
              <small>{{ reservationCurrentStateLabel(reservation) }}</small>
            </li>
          </TransitionGroup>
        </div>
      </section>

      <section class="right-column panel">
        <h2>オブジェクト作成・操作</h2>

        <div class="create-actions">
          <button class="action-btn" @click="openCreateModal('createFacility', '施設を追加')">施設を追加</button>
          <button class="action-btn" @click="openCreateModal('createOnlineBase', 'オンラインベースを追加')">
            オンラインベースを追加
          </button>
          <button class="action-btn" @click="openCreateModal('createUser', '利用者を追加')">利用者を追加</button>
        </div>

        <div class="entity-list">
          <TransitionGroup name="list-move" tag="div" class="cards-column">
            <article
              v-for="block in rightColumnBlocks"
              :key="`${block.kind}_${block.id}`"
              :ref="(el) => setRightRef(`right_${block.kind}_${block.id}`, el)"
              class="entity-card"
              :class="[
                block.kind === 'facility' ? 'tone-facility' : '',
                block.kind === 'onlineBase' ? 'tone-green' : '',
                block.kind === 'user' ? 'tone-red' : '',
                block.kind === 'facility' ? { selected: isCardSelected('facility', block.id), highlighted: isFacilityHighlighted(block.id) } : {},
                block.kind === 'onlineBase'
                  ? { selected: isCardSelected('onlineBase', block.id), highlighted: isOnlineBaseHighlighted(block.id) }
                  : {},
                block.kind === 'user' ? { selected: isCardSelected('user', block.id) } : {},
              ]"
              @click="
                block.kind === 'facility'
                  ? selectEntity('facility', block.id)
                  : block.kind === 'onlineBase'
                    ? selectEntity('onlineBase', block.id)
                    : selectEntity('user', block.id)
              "
            >
              <header>
                <strong>{{ block.entity.name }}</strong>
                <small>{{ block.id }}</small>
              </header>

              <div class="card-actions" v-if="block.kind === 'facility'">
                <button class="tiny-btn" @click.stop="openCreateModal('createReception', '予約受付を追加', block.id)">
                  予約受付を追加
                </button>
                <div class="state-change-row">
                  <select
                    class="state-select"
                    :value="getStateSelection('facility', block.id)"
                    :disabled="stateOptionsForActor('facility', block.id).length === 0"
                    @change="onStateSelectionChange('facility', block.id, $event)"
                  >
                    <option value="" disabled v-if="stateOptionsForActor('facility', block.id).length === 0">
                      変更可能な状態なし
                    </option>
                    <option
                      v-for="state in stateOptionsForActor('facility', block.id)"
                      :key="`facility_${block.id}_${state}`"
                      :value="String(state)"
                    >
                      {{ stateName(state) }}
                    </option>
                  </select>
                  <button class="tiny-btn" :disabled="!canApplyStateChange('facility', block.id)" @click.stop="applyStateChange('facility', block.id)">
                    状態変更
                  </button>
                </div>
              </div>

              <div class="nested-list" v-if="block.kind === 'facility'">
                <p class="nested-title">予約受付</p>
                <p v-if="block.entity.receptions.length === 0" class="empty">未作成</p>
                <button
                  v-for="reception in block.entity.receptions"
                  :key="reception.id"
                  :ref="(el) => setRightRef(`right_reception_${reception.id}`, el)"
                  class="nested-card"
                  :class="{ selected: isCardSelected('reception', reception.id) }"
                  @click.stop="selectEntity('reception', reception.id)"
                >
                  <span>{{ reception.name }}</span>
                  <small>時間未定: {{ reception.isUndecidedTime ? 'true' : 'false' }}</small>
                </button>
              </div>

              <div class="card-actions" v-if="block.kind === 'onlineBase'">
                <button class="tiny-btn" @click.stop="openCreateModal('createBooth', 'ブースを追加', block.id)">
                  ブースを追加
                </button>
                <button class="tiny-btn" @click.stop="openCreateModal('createWaitingRoom', '時間未定予約待合を追加', block.id)">
                  時間未定予約待合を追加
                </button>
                <button
                  class="tiny-btn"
                  :disabled="!selectedReservationComputed || !actionable.canOnlineBaseAssignWaiting || !isOnlineBaseHighlighted(block.id)"
                  v-if="selectedConcrete() && !selectedConcrete()?.waitingRoomId"
                  @click.stop="applyAutoOrOpenAssignWaiting(block.id)"
                >
                  時間未定予約待合を割当
                </button>
                <div class="state-change-row">
                  <select
                    class="state-select"
                    :value="getStateSelection('onlineBase', block.id)"
                    :disabled="stateOptionsForActor('onlineBase', block.id).length === 0"
                    @change="onStateSelectionChange('onlineBase', block.id, $event)"
                  >
                    <option value="" disabled v-if="stateOptionsForActor('onlineBase', block.id).length === 0">
                      変更可能な状態なし
                    </option>
                    <option
                      v-for="state in stateOptionsForActor('onlineBase', block.id)"
                      :key="`onlineBase_${block.id}_${state}`"
                      :value="String(state)"
                    >
                      {{ stateName(state) }}
                    </option>
                  </select>
                  <button class="tiny-btn" :disabled="!canApplyStateChange('onlineBase', block.id)" @click.stop="applyStateChange('onlineBase', block.id)">
                    状態変更
                  </button>
                </div>
              </div>

              <div class="nested-list" v-if="block.kind === 'onlineBase'">
                <p class="nested-title">ブース</p>
                <p v-if="block.entity.booths.length === 0" class="empty">未作成</p>
                <article
                  v-for="booth in block.entity.booths"
                  :key="booth.id"
                  class="nested-card"
                  :class="{ selected: isCardSelected('booth', booth.id) }"
                  @click.stop="selectEntity('booth', booth.id)"
                >
                  <span>{{ booth.name }}</span>
                  <button
                    class="mini-btn"
                    :disabled="!canCreateReservationFromBooth(booth.id)"
                    @click.stop="openReservationModal('booth', booth.id)"
                  >
                    新規予約作成
                  </button>
                </article>
              </div>

              <div class="nested-list" v-if="block.kind === 'onlineBase'">
                <p class="nested-title">時間未定予約待合</p>
                <p v-if="block.entity.waitingRooms.length === 0" class="empty">未作成</p>
                <button
                  v-for="waiting in block.entity.waitingRooms"
                  :key="waiting.id"
                  :ref="(el) => setRightRef(`right_waitingRoom_${waiting.id}`, el)"
                  class="nested-card"
                  :class="{ selected: isCardSelected('waitingRoom', waiting.id) }"
                  @click.stop="selectEntity('waitingRoom', waiting.id)"
                >
                  <span>{{ waiting.name }}</span>
                </button>
              </div>

              <div class="card-actions" v-if="block.kind === 'user'">
                <button
                  class="tiny-btn"
                  :disabled="!reservationCreationEnabledForUsers"
                  @click.stop="openReservationModal('user', block.id)"
                >
                  新規予約作成
                </button>
              </div>
            </article>
          </TransitionGroup>
        </div>
      </section>
    </main>

    <div class="modal-backdrop" v-if="modal.open">
      <div class="modal-card">
        <h3>{{ modal.title }}</h3>

        <template v-if="modal.kind === 'createFacility' || modal.kind === 'createOnlineBase' || modal.kind === 'createUser' || modal.kind === 'createBooth' || modal.kind === 'createWaitingRoom'">
          <label>
            名称
            <input v-model="createForm.name" type="text" maxlength="40" />
          </label>
          <p class="error" v-if="createForm.error">{{ createForm.error }}</p>
        </template>

        <template v-if="modal.kind === 'createReception'">
          <label>
            名称
            <input v-model="createForm.name" type="text" maxlength="40" />
          </label>
          <label class="checkbox">
            <input v-model="createForm.isUndecidedTime" type="checkbox" />
            時間未定
          </label>
          <p class="error" v-if="createForm.error">{{ createForm.error }}</p>
        </template>

        <template v-if="modal.kind === 'createReservation'">
          <label v-if="reservationForm.mode === 'booth'">
            非ユーザー利用者名
            <input v-model="reservationForm.nonUserName" type="text" maxlength="40" />
          </label>

          <div class="rows-head">
            <strong>具体予約</strong>
          </div>

          <div class="reservation-rows">
            <div class="reservation-row" v-for="(row, index) in reservationForm.rows" :key="index">
              <select v-model="row.receptionId">
                <option value="">予約先予約受付を選択</option>
                <option v-for="reception in receptions" :key="reception.id" :value="reception.id">
                  {{ reception.name }}（{{ findFacility(reception.facilityId)?.name }}）
                </option>
              </select>
              <button class="mini-btn" :disabled="reservationForm.rows.length <= 1" @click="removeConcreteRow(index)">
                削除
              </button>
            </div>
          </div>
          <div class="add-row-action">
            <button class="mini-btn" @click="addConcreteRow">予約先追加</button>
          </div>
          <p class="error" v-if="reservationForm.error">{{ reservationForm.error }}</p>
        </template>

        <template v-if="modal.kind === 'assignWaitingRoom'">
          <div class="waiting-list">
            <label v-for="item in waitingCandidatesForModal" :key="item.id" class="radio-item">
              <input v-model="waitingAssignForm.selectedWaitingRoomId" type="radio" :value="item.id" />
              {{ item.name }}
            </label>
          </div>
          <p class="error" v-if="waitingAssignForm.error">{{ waitingAssignForm.error }}</p>
        </template>

        <div class="modal-actions">
          <button class="action-btn secondary" @click="clearModalState">キャンセル</button>
          <button
            class="action-btn"
            v-if="modal.kind === 'assignWaitingRoom'"
            :disabled="!waitingAssignForm.selectedWaitingRoomId"
            @click="assignWaitingRoom"
          >
            割当
          </button>
          <button
            class="action-btn"
            v-else-if="modal.kind"
            @click="modal.kind === 'createReservation' ? submitCreateReservation() : submitCreateModal()"
          >
            Submit
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
:global(html),
:global(body),
:global(#app) {
  width: 100%;
  height: 100%;
  min-width: 1024px;
  min-height: 800px;
}

:global(body) {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  color: #1f2937;
  background: #f3f4f6;
}

* {
  box-sizing: border-box;
}

.app-root {
  width: 100%;
  height: 100%;
  min-width: 1024px;
  min-height: 800px;
  margin: 0;
  padding: 12px;
  display: grid;
  grid-template-rows: auto 1fr;
  gap: 10px;
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #ffffff;
  border: 1px solid #d1d5db;
  border-radius: 12px;
  padding: 10px 12px;
}

.header h1 {
  margin: 0;
  font-size: 18px;
}

.layout {
  position: relative;
  display: grid;
  grid-template-columns: 48% 52%;
  gap: 10px;
  min-height: 0;
}

.cross-line-layer {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 30;
}

.cross-line-layer line {
  stroke: #6b7280;
  stroke-width: 1.5;
}

.panel {
  background: #ffffff;
  border: 1px solid #d1d5db;
  border-radius: 12px;
  padding: 10px;
  min-height: 0;
}

.left-column {
  display: grid;
  grid-template-rows: 40% 60%;
  gap: 8px;
}

.top-list,
.bottom-detail {
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  padding: 8px;
  min-height: 0;
  overflow: auto;
}

h2,
h3,
h4,
p {
  margin: 0;
}

h2 {
  font-size: 15px;
  margin-bottom: 8px;
}

h3 {
  font-size: 14px;
  margin-bottom: 8px;
}

.empty {
  color: #6b7280;
  font-size: 12px;
}

.action-hint {
  margin: 6px 0 8px;
  font-size: 12px;
  color: #4b5563;
}

.reservation-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 6px;
}

.reservation-item {
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  padding: 8px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #ffffff;
  cursor: pointer;
}

.reservation-item p {
  font-size: 12px;
  color: #374151;
}

.reservation-item small {
  font-size: 11px;
  color: #4b5563;
}

.reservation-item.active {
  border-width: 2px;
  border-color: #1d4ed8;
}

.reservation-item.highlighted {
  background: #eff6ff;
}

.detail-body {
  display: grid;
  gap: 10px;
}

.concrete-selector {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
}

.concrete-selector select {
  flex: 1;
}

.detail-canvas {
  position: relative;
  border: 1px solid #d1d5db;
  border-radius: 10px;
  padding: 10px;
  min-height: 220px;
  z-index: 5;
}

.related-grid {
  position: relative;
  display: grid;
  gap: 8px;
  z-index: 1;
}

.mini-card {
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  background: #ffffff;
  padding: 8px;
}

.mini-card h4 {
  font-size: 12px;
  margin-bottom: 4px;
}

.mini-card p {
  font-size: 12px;
  color: #111827;
}

.mini-card small {
  font-size: 11px;
  color: #4b5563;
}

.mini-card.flash-highlight {
  animation: detail-flash 0.7s ease;
  border-color: #f59e0b;
  box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.35);
}

@keyframes detail-flash {
  0% {
    filter: brightness(1.35);
    transform: scale(1.01);
  }
  100% {
    filter: brightness(1);
    transform: scale(1);
  }
}

.history-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  gap: 6px;
  max-height: 150px;
  overflow: auto;
}

.history-list li {
  display: grid;
  gap: 2px;
  font-size: 11px;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 6px;
}

.right-column {
  overflow: auto;
  display: grid;
  grid-auto-rows: min-content;
  align-content: start;
  gap: 10px;
  z-index: 5;
}

.create-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  position: sticky;
  top: 0;
  z-index: 5;
  background: #ffffff;
  padding: 4px 0 8px;
}

.action-btn,
.ghost-btn,
.tiny-btn,
.mini-btn {
  border: 1px solid #1f2937;
  border-radius: 8px;
  background: #ffffff;
  color: #111827;
  padding: 6px 10px;
  cursor: pointer;
  font-size: 12px;
}

.create-actions .action-btn {
  height: 36px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.action-btn:disabled,
.tiny-btn:disabled,
.mini-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.action-btn {
  background: #2563eb;
  color: #ffffff;
  border-color: #2563eb;
}

.action-btn.secondary,
.ghost-btn {
  background: #ffffff;
  color: #1f2937;
}

.entity-list {
  display: grid;
  align-content: start;
  gap: 8px;
}

.cards-column {
  display: grid;
  gap: 8px;
}

.entity-card {
  border: 2px solid #4b5563;
  border-radius: 12px;
  padding: 8px;
  background: #f9fafb;
  color: #111827;
  display: grid;
  gap: 8px;
}

.entity-card header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
}

.entity-card header small {
  color: #374151;
  font-size: 11px;
}

.entity-card.selected,
.entity-card.highlighted,
.nested-card.selected,
.mini-card.highlighted {
  border-width: 3px;
}

.entity-card.highlighted {
  color: #ffffff;
}

.entity-card.tone-facility.highlighted {
  background: #1d4ed8;
}

.entity-card.tone-green.highlighted {
  background: #166534;
}

.entity-card.tone-red.highlighted {
  background: #991b1b;
}

.entity-card.highlighted header small,
.entity-card.highlighted .nested-title {
  color: #ffffff;
}

.tone-green {
  border-color: #166534;
  background: #ecfdf5;
}

.tone-facility {
  border-color: #1d4ed8;
  background: #dbeafe;
}

.tone-red {
  border-color: #991b1b;
  background: #fef2f2;
}

.card-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.state-change-row {
  display: flex;
  align-items: center;
  gap: 6px;
}

.state-select {
  min-width: 140px;
}

.nested-list {
  border: 1px solid #d1d5db;
  border-radius: 8px;
  padding: 6px;
  display: grid;
  gap: 5px;
}

.nested-title {
  font-size: 12px;
  font-weight: 600;
}

.nested-card {
  border: 2px solid #9ca3af;
  border-radius: 8px;
  background: #ffffff;
  padding: 6px;
  text-align: left;
  color: #111827;
  font-size: 12px;
  display: grid;
  gap: 4px;
  cursor: pointer;
}

.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(17, 24, 39, 0.35);
  display: grid;
  place-items: center;
  z-index: 200;
}

.modal-card {
  width: 460px;
  max-width: 92vw;
  background: #ffffff;
  border: 1px solid #d1d5db;
  border-radius: 12px;
  padding: 12px;
  display: grid;
  gap: 10px;
}

label {
  display: grid;
  gap: 4px;
  font-size: 12px;
}

input,
select {
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  padding: 6px 8px;
  font-size: 12px;
}

.checkbox {
  display: flex;
  align-items: center;
  gap: 6px;
}

.checkbox input {
  width: auto;
}

.error {
  color: #b91c1c;
  font-size: 12px;
}

.rows-head {
  display: flex;
  align-items: center;
  justify-content: flex-start;
}

.add-row-action {
  display: flex;
  justify-content: flex-start;
}

.reservation-rows {
  display: grid;
  gap: 6px;
}

.reservation-row {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 6px;
}

.waiting-list {
  display: grid;
  gap: 6px;
  max-height: 200px;
  overflow: auto;
}

.radio-item {
  display: flex;
  align-items: center;
  gap: 8px;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}

.list-move-move,
.related-move-move {
  transition: transform 0.3s ease;
}

.list-move-enter-active,
.list-move-leave-active,
.related-move-enter-active,
.related-move-leave-active {
  transition: all 0.25s ease;
}

.list-move-enter-from,
.related-move-enter-from {
  opacity: 0;
  transform: translateY(8px);
}

.list-move-leave-to,
.related-move-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}
</style>
