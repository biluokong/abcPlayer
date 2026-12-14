<script setup>
import { DocumentCopy, Loading } from '@element-plus/icons-vue'
import { ref } from 'vue'
import { ElMessage } from 'element-plus'

// 番茄简谱文本
const fqText = ref('')
// 转换结果
const convertText = ref('')
// UI 状态
const isRendering = ref(false)
// 移调距离，一个单位代表移动一个半音，降为负值，升为正值
const tone = ref('C')
// 大调音阶相对主音的半音数
const MAJOR_SCALE = [0, 2, 4, 5, 7, 9, 11];

// 音名到半音
const NOTE_BASE = {
  C: 0, D: 2, E: 4, F: 5, G: 7, A: 9, B: 11
};

// 升号优先映射：pc -> [简谱数字, 升降(-1/0/+1)]
const SHARP_MAP = [
  [1, 0],  // 0
  [1, 1],  // 1
  [2, 0],  // 2
  [2, 1],  // 3
  [3, 0],  // 4
  [4, 0],  // 5
  [4, 1],  // 6
  [5, 0],  // 7
  [5, 1],  // 8
  [6, 0],  // 9
  [6, 1],  // 10
  [7, 0]   // 11
];

// 降号优先映射
const FLAT_MAP = [
  [1, 0],   // 0
  [2, -1],  // 1
  [2, 0],   // 2
  [3, -1],  // 3
  [3, 0],   // 4
  [4, 0],   // 5
  [5, -1],  // 6
  [5, 0],   // 7
  [6, -1],  // 8
  [6, 0],   // 9
  [7, -1],  // 10
  [7, 0]    // 11
];

function mod(n, m) {
  return ((n % m) + m) % m;
}

function parseKey(key) {
  const s = String(key).trim();
  const m = /^([A-Ga-g])([#b]?)(m?)$/.exec(s);
  if (!m) {
    throw new Error(`无法识别调号: ${key}`);
  }
  if (m[3]) {
    throw new Error(`暂不支持小调调号: ${key}`);
  }

  const base = NOTE_BASE[m[1].toUpperCase()];
  const acc = m[2] === '#' ? 1 : m[2] === 'b' ? -1 : 0;

  return {
    tonic: mod(base + acc, 12),
    text: s
  };
}

function octaveOffset(octStr) {
  let n = 0;
  for (const ch of octStr) {
    if (ch === "'") n++;
    else if (ch === ',') n--;
  }
  return n;
}

function transposeQBody(body, oldTonic, newTonic, map) {
  // 只匹配 1~7，不匹配休止符 0
  return body.replace(
      /([1-7])([#b]?)([',]*)/g,
      (match, dStr, accStr, octStr) => {
        const degree = Number(dStr);
        const acc = accStr === '#' ? 1 : accStr === 'b' ? -1 : 0;
        const oct = octaveOffset(octStr);

        // 原谱中的实际半音位置
        const abs = oldTonic + MAJOR_SCALE[degree - 1] + acc + 12 * oct;

        // 相对新调主音的位置
        const rel = abs - newTonic;
        const pc = mod(rel, 12);
        const outOct = Math.floor(rel / 12);

        const [newDegree, newAcc] = map[pc];
        const accChar = newAcc === 1 ? '#' : newAcc === -1 ? 'b' : '';
        const octChar =
            outOct > 0 ? "'".repeat(outOct) :
                outOct < 0 ? ','.repeat(-outOct) :
                    '';

        return String(newDegree) + accChar + octChar;
      }
  );
}

/**
 * 自动更新番茄简谱音符，使其适配新调号。
 *
 * @param {string} text 番茄简谱全文
 * @param {string} newKey 新调号，例如 "D"、"F#"、"Bb"
 * @param {object} [options]
 * @param {string} [options.oldKey] 强制指定旧调号；不传则从 D: 行读取，读不到默认 C
 * @param {'sharp'|'flat'} [options.prefer='sharp'] 临时升降号优先使用升号还是降号
 * @param {boolean} [options.updateHeader=true] 是否同时更新 D: 行调号
 * @returns {string} 更新后的简谱文本
 */
function updateFqJianpu(text, newKey, options = {}) {
  const oldKeyMatch = text.match(/^\s*D\s*:\s*([A-Ga-g][#b]?m?)/m);
  const oldKeyText = options.oldKey || (oldKeyMatch && oldKeyMatch[1]) || 'C';

  const oldKey = parseKey(oldKeyText);
  const newKeyInfo = parseKey(newKey);

  const map = options.prefer === 'flat' ? FLAT_MAP : SHARP_MAP;

  let out = text;

  // 更新描述头里的 D: 调号
  if (options.updateHeader !== false) {
    out = out.replace(
        /^(\s*D\s*:\s*)([A-Ga-g][#b]?m?)/m,
        (match, prefix) => prefix + newKeyInfo.text
    );
  }

  // 只处理 Q: 行
  out = out.replace(
      /^(\s*Q\s*:\s*)([^\r\n]*)/gm,
      (match, prefix, body) => {
        return prefix + transposeQBody(body, oldKey.tonic, newKeyInfo.tonic, map);
      }
  );

  return out;
}

// 转换
async function convert() {
  const content = fqText.value.trim()
  if (!content) return
  isRendering.value = true
  convertText.value = updateFqJianpu(content, tone.value)
  isRendering.value = false
}

// 复制
function handleCopy() {
  navigator.clipboard.writeText(convertText.value)
  ElMessage.success('复制成功')
}
</script>

<template>
  <div class="container">
    <!-- 主内容区 -->
    <main class="main-content">
      <!-- 左侧：番茄简谱编辑 -->
      <div class="panel left-panel">
        <div class="panel-header">
          <span class="panel-title">番茄简谱文本</span>
          <div class="buttons">
            <el-select v-model="tone" size="small" style="width: 100px">
              <!--C大调、G大调、D大调、A大调、E大调、B大调、F#大调（升F大调）、F大调、Bb大调（降B大调）、Eb大调（降E大调）、Ab大调（降A大调）、Db大调（降D大调）‌。-->
              <el-option label="C大调" value="C"/>
              <el-option label="G大调" value="G"/>
              <el-option label="D大调" value="D"/>
              <el-option label="A大调" value="A"/>
              <el-option label="E大调" value="E"/>
              <el-option label="B大调" value="B"/>
              <el-option label="F#大调" value="F#"/>
              <el-option label="F大调" value="F"/>
              <el-option label="Bb大调" value="Bb"/>
              <el-option label="Eb大调" value="Eb"/>
              <el-option label="Ab大调" value="Ab"/>
              <el-option label="Db大调" value="Db"/>
            </el-select>
            <el-button size="small" type="success" @click="convert">
              转换
            </el-button>
          </div>
        </div>

        <div class="panel-body">
          <el-input
              v-model="fqText"
              style="width: 100%"
              :rows="25"
              type="textarea"
              placeholder="在这里输入ABC格式的乐谱..."
              resize="none"
          />
        </div>
      </div>

      <!-- 右侧：ABC谱 -->
      <div class="panel right-panel">
        <div class="panel-header">
          <span class="panel-title">转换结果</span>
          <div class="buttons">
            <el-button size="small" type="success" @click="handleCopy">
              <el-icon>
                <DocumentCopy/>
              </el-icon>
              &nbsp;复制
            </el-button>
          </div>
        </div>

        <div class="panel-body sheet-container">
          <div v-if="isRendering" class="loading-overlay">
            <el-icon class="is-loading" :size="32">
              <Loading/>
            </el-icon>
            <span>渲染中...</span>
          </div>
          <div class="abc-box">{{ convertText }}</div>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped lang="less">
.container {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 12px;
  box-sizing: border-box;
}

.main-content {
  display: flex;
  gap: 16px;
  flex: 1;
  min-height: 0;
}

.panel {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  transition: box-shadow 0.3s ease;

  &:hover {
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
  }
}

.left-panel {
  width: 40%;
  min-width: 350px;
}

.right-panel {
  flex: 1;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid #ebeef5;
  background: #fafafa;

  .buttons {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .panel-title {
    font-size: 14px;
    font-weight: 600;
    color: #303133;
  }
}

.panel-body {
  flex: 1;
  padding: 12px;
  overflow: auto;
  position: relative;

  :deep(.el-textarea__inner) {
    font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
    font-size: 13px;
    line-height: 1.6;
    resize: none;
    border: none;
    background: #f9fafb;

    &:focus {
      background: #ffffff;
      box-shadow: inset 0 0 0 1px #409eff;
    }
  }
}

.loading-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  background: rgba(255, 255, 255, 0.9);
  z-index: 10;
  color: #409eff;
  font-size: 14px;
}

.abc-box {
  white-space: pre-wrap;
  word-break: break-all;
  font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
  font-size: 14px;
  line-height: 1.8;
  color: #303133;
  text-align: left;
}
</style>