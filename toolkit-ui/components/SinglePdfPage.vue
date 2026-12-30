<template lang="pug">
.sip.pdfViewer(ref="pageEle")
</template>
<script setup lang="ts">
import _ from 'lodash'

const props = defineProps({
  document: {
    type: Object,
    required: true
  },
  page: {
    type: Number,
    required: true
  },
  pageAnchor: {
    type: Number,
    default: 0
  },
  clickAnchor: {
    type: Array,
    default: () => []
  },
  highlight: {
    type: String,
    default: ''
  },
  noScroll: {
    type: Boolean,
    default: true
  },
  scale: {
    type: Number,
    default: 0.95
  }
})

const emit = defineEmits(['loaded', 'visible'])

const pageEle = ref(null)
const pdfViewer = shallowRef(null)

const isVisible = useElementVisibility(pageEle)

watch(isVisible, (newVal) => {
  if (newVal) {
    emit('visible')
  }
})

const pdf2CssUnits = computed(() => {
  if (!props.document) {
    return 1
  }
  return _.get(window, 'pdfjsLib.PixelsPerInch.PDF_TO_CSS_UNITS', 1)
})

function setScale (scale: number): void {
  const viewer = pdfViewer.value
  if (viewer) {
    const scroller = viewer.container.parentElement
    const { scrollTop, scrollLeft } = scroller
    const previousScale = viewer.currentScale
    const newScale = scale / pdf2CssUnits.value

    // PDF.js can scroll synchronously when setting the scale or showing the
    // initial page of a chunk. Never restore an old position on a timer.
    viewer.currentScale = newScale
    if (viewer.currentPageNumber !== props.page) {
      viewer.currentPageNumber = props.page
    }
    if (props.noScroll) {
      scroller.scrollTop = scrollTop
      scroller.scrollLeft = scrollLeft
    }

    if (props.clickAnchor.length !== 0) {
      const scaleDiff = (newScale / previousScale) - 1
      const rect = scroller.getBoundingClientRect()
      const scrollAnchorX = props.clickAnchor[0] - rect.left
      const scrollAnchorY = props.clickAnchor[1] - rect.top

      scroller.scrollLeft += scrollAnchorX * scaleDiff
      scroller.scrollTop += scrollAnchorY * scaleDiff
    }
  }
}

function renderPdf () {
  const pdfjsViewer = window.pdfjsViewer

  if (!pageEle.value) {
    return
  }

  const eventBus = new pdfjsViewer.EventBus()
  const linkService = new pdfjsViewer.PDFLinkService({ eventBus })

  // Each view shows one fixed page of a shared chunk. A find can select a
  // different page, and even assigning the same page scrolls the viewer.
  const findController = new pdfjsViewer.PDFFindController({
    eventBus,
    linkService: {
      get pagesCount () { return linkService.pagesCount },
      get page () { return props.page },
      set page (page: number) {
        if (!props.noScroll && page === props.page) {
          linkService.page = page
        }
      }
    }
  })
  // The text layer also scrolls the selected match independently of page navigation.
  const scrollMatchIntoView = findController.scrollMatchIntoView.bind(findController)
  findController.scrollMatchIntoView = (match) => {
    if (!props.noScroll) {
      scrollMatchIntoView(match)
    }
  }

  const pdfSinglePageViewer = new pdfjsViewer.PDFSinglePageViewer({
    container: pageEle.value.parentElement,
    viewer: pageEle.value,
    eventBus,
    linkService,
    findController,
    removePageBorders: true
  })
  linkService.setViewer(pdfSinglePageViewer)

  function updateHighlight (query: string, previous?: string) {
    if (!pdfViewer.value) {
      return // pagesinit will use the latest query
    }
    if (previous) {
      eventBus.dispatch('findbarclose')
    }
    if (query) {
      eventBus.dispatch('find', {
        type: '',
        query,
        phraseSearch: true,
        highlightAll: true
      })
    }
  }

  watch(() => props.highlight, updateHighlight)

  eventBus.on('pagesinit', () => {
    pdfViewer.value = pdfSinglePageViewer
    setScale(props.scale)
    updateHighlight(props.highlight)
    emit('loaded')
  })

  pdfSinglePageViewer.setDocument(props.document)
  linkService.setDocument(props.document, null)
}

onMounted(renderPdf)

watch(() => props.scale, (newScale) => {
  if (pdfViewer.value) {
    setScale(newScale)
  }
})

</script>
<style lang="scss" scoped>
.sip.pdfViewer {
  ::v-deep() {
    .page {
      box-sizing: content-box;
      box-shadow:0px 0px 4px 2px rgba( 0, 0, 0, 0.2 );
    }
    .textLayer .highlight {
      border-radius: 0.125rem;
      background: #060;
    }
  }
}
</style>
