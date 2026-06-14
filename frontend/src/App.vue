<template>
  <div class="flex h-screen">
    <!-- Left: Document list -->
    <div class="w-64 bg-gray-900 p-4 flex flex-col gap-3 border-r border-gray-800">
      <h1 class="text-lg font-bold text-amber-400">古籍 OCR 标注平台</h1>

      <div>
        <label class="block bg-amber-500 text-black text-center py-2 rounded cursor-pointer hover:bg-amber-400 text-sm font-medium">
          上传古籍图片
          <input type="file" accept="image/*" @change="onUpload" class="hidden" />
        </label>
      </div>

      <button @click="store.loadMockDocument()" class="bg-gray-800 py-2 rounded text-sm hover:bg-gray-700">
        加载示例文档
      </button>

      <!-- Search -->
      <div>
        <input v-model="store.searchQuery" @input="store.searchInDocuments(store.searchQuery)"
          placeholder="全文检索..." class="w-full bg-gray-800 rounded px-3 py-2 text-sm" />
        <div v-if="store.searchResults.length" class="mt-1 space-y-1">
          <div v-for="r in store.searchResults" :key="r.id" class="bg-gray-800 rounded p-1 text-xs">
            {{ r.text }} <span class="text-gray-500">{{ (r.confidence * 100).toFixed(0) }}%</span>
          </div>
        </div>
      </div>

      <!-- Document list -->
      <div class="flex-1 overflow-y-auto space-y-1">
        <div v-for="d in store.documents" :key="d.id" @click="store.currentDoc = d"
          class="bg-gray-800 rounded p-2 cursor-pointer text-sm"
          :class="store.currentDoc?.id === d.id ? 'ring-1 ring-amber-500' : ''">
          {{ d.name }}
          <div class="text-xs text-gray-500">{{ d.results.length }} 行识别</div>
        </div>
      </div>

      <!-- Export -->
      <button @click="doExport" class="bg-green-700 py-2 rounded text-sm hover:bg-green-600">
        导出 TEI/XML
      </button>
    </div>

    <!-- Center: Image + OCR overlay -->
    <div class="flex-1 relative bg-gray-950 overflow-hidden">
      <ImageCanvas v-if="store.currentDoc" />
      <div v-else class="flex items-center justify-center h-full text-gray-600">
        请上传古籍图片或加载示例文档
      </div>
    </div>

    <!-- Right: OCR results & annotations -->
    <div class="w-80 bg-gray-900 p-4 flex flex-col gap-3 border-l border-gray-800 overflow-y-auto">
      <div class="flex items-center justify-between">
        <h3 class="text-amber-300 font-bold text-sm">OCR 识别结果</h3>
        <span v-if="store.currentDoc" class="text-xs text-yellow-400">
          ⚠ {{ store.suspiciousCount }} 条待复核
        </span>
      </div>

      <template v-if="store.currentDoc">
        <!-- Confidence filter controls -->
        <div class="space-y-2 bg-gray-800 rounded p-2">
          <div class="flex items-center justify-between text-xs">
            <span class="text-gray-400">置信度阈值</span>
            <span class="text-white font-mono">{{ (store.confidenceThreshold * 100).toFixed(0) }}%</span>
          </div>
          <input type="range" v-model.number="store.confidenceThreshold"
            min="0.5" max="1" step="0.05"
            class="w-full h-1 bg-gray-700 rounded-lg appearance-none cursor-pointer accent-amber-500" />

          <div class="flex gap-1">
            <button v-for="opt in sortOptions" :key="opt.value"
              @click="store.sortMode = opt.value"
              class="flex-1 text-xs py-1 rounded transition-colors"
              :class="store.sortMode === opt.value
                ? 'bg-amber-600 text-black font-medium'
                : 'bg-gray-700 text-gray-300 hover:bg-gray-600'">
              {{ opt.label }}
            </button>
          </div>

          <label class="flex items-center gap-2 text-xs text-gray-300 cursor-pointer">
            <input type="checkbox" v-model="store.showSuspiciousOnly"
              class="accent-amber-500 rounded" />
            仅显示可疑内容
          </label>
        </div>

        <!-- Filtered results list -->
        <div class="space-y-2 flex-1 overflow-y-auto">
          <div v-for="r in store.filteredResults" :key="r.id"
            class="rounded p-2 text-sm border-l-4"
            :class="store.needsReview(r)
              ? 'bg-red-900/30 border-l-red-500'
              : 'bg-gray-800 border-l-transparent'">
            <div class="flex justify-between items-center">
              <span class="text-white font-medium">{{ r.text }}</span>
              <span class="text-xs px-2 py-0.5 rounded"
                :class="store.needsReview(r)
                  ? 'bg-red-900 text-red-300'
                  : 'bg-green-900 text-green-400'">
                {{ (r.confidence * 100).toFixed(0) }}%
              </span>
            </div>
            <div class="text-xs text-gray-400 mt-1">
              简体: {{ store.convertVariant(r.text) }}
            </div>
            <input v-model="r.corrected" placeholder="人工校正..."
              class="w-full bg-gray-700 rounded px-2 py-1 text-xs mt-1"
              :class="store.needsReview(r) && !r.corrected ? 'ring-1 ring-red-500' : ''" />
          </div>
          <div v-if="!store.filteredResults.length" class="text-gray-600 text-xs text-center py-4">
            没有符合条件的结果
          </div>
        </div>
      </template>

      <h3 class="text-amber-300 font-bold text-sm mt-4">标注列表</h3>
      <div v-if="store.currentDoc" class="space-y-1">
        <div v-for="a in store.currentDoc.annotations" :key="a.id"
          class="bg-gray-800 rounded p-2 text-xs flex justify-between">
          <span>[{{ a.type }}] {{ a.label }}: {{ a.content }}</span>
          <button @click="store.removeAnnotation(a.id)" class="text-red-400 hover:underline">删除</button>
        </div>
        <div v-if="!store.currentDoc.annotations.length" class="text-gray-600 text-xs">
          在图片上拖拽框选区域添加标注
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useOcrStore } from './store/ocr'
import type { SortMode } from './store/ocr'
import ImageCanvas from './components/ImageCanvas.vue'

const store = useOcrStore()

const sortOptions: { label: string; value: SortMode }[] = [
  { label: '待复核优先', value: 'needs-review' },
  { label: '置信度↑', value: 'confidence-asc' },
  { label: '置信度↓', value: 'confidence-desc' },
  { label: '原始顺序', value: 'default' },
]

function onUpload(e: Event) {
  const file = (e.target as HTMLInputElement).files?.[0]
  if (file) store.uploadAndOCR(file)
}

function doExport() {
  const tei = store.exportTEI()
  if (!tei) return
  const blob = new Blob([tei], { type: 'application/xml' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = `${store.currentDoc?.name || 'export'}.xml`
  a.click()
  URL.revokeObjectURL(url)
}
</script>
