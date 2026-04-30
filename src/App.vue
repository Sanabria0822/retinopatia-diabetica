<template>
  <div class="app">
    <div class="hero">
      <div>
        <h1>Sistema de Detección de Retinopatía Diabética</h1>
        <p>Sube una imagen de retina para obtener un diagnóstico visual rápido y confiable.</p>
      </div>
    </div>

    <div class="card">
      <div class="upload-section">
        <label class="file-label">
          <span>Seleccionar imagen</span>
          <input type="file" accept="image/*" @change="handleFile" />
        </label>
      </div>

      <div v-if="preview" class="preview card-secondary">
        <h2>Vista previa</h2>
        <img :src="preview" alt="preview" />
        <button class="primary-button analyze-button" @click="sendImage" :disabled="loading">
          {{ loading ? "Analizando..." : "Analizar Imagen" }}
        </button>
      </div>

      <div v-if="resultado" class="result card-secondary">
        <h2>Resultado del análisis</h2>
        <div class="result-grid">
          <div>
            <p class="label">Diagnóstico</p>
            <p class="value">{{ resultado.diagnostico }}</p>
          </div>
          <div>
            <p class="label">Confianza</p>
            <p class="value">{{ resultado.confianza }}%</p>
          </div>
        </div>

        <div class="probabilities">
          <h3>Probabilidades</h3>
          <ul>
            <li v-for="(p, i) in resultado.probabilidades" :key="i">
              Clase {{ i }}: {{ (p * 100).toFixed(2) }}%
            </li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      file: null,
      preview: null,
      resultado: null,
      loading: false
    }
  },

  methods: {
    handleFile(event) {
      this.file = event.target.files[0]

      if (this.file) {
        this.preview = URL.createObjectURL(this.file)
        this.resultado = null
      }
    },

    async sendImage() {
      if (!this.file) {
        alert("Por favor selecciona una imagen")
        return
      }

      this.loading = true

      const formData = new FormData()
      formData.append("file", this.file)

      try {
        const response = await fetch("http://127.0.0.1:5000/predict", {
          method: "POST",
          body: formData
        })

        if (!response.ok) {
          throw new Error("Error en el servidor")
        }

        const data = await response.json()
        this.resultado = data
      } catch (error) {
        console.error(error)
        alert("Error conectando con el backend")
      } finally {
        this.loading = false
      }
    }
  }
}
</script>

<style>
* {
  box-sizing: border-box;
}

html,
body,
#app {
  min-height: 100%;
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #0f2540 0%, #1b476a 45%, #3b6c9a 100%);
  color: #eff6ff;
}

.app {
  max-width: 960px;
  margin: 0 auto;
  padding: 32px 24px 48px;
}

.hero {
  text-align: center;
  margin-bottom: 32px;
  padding: 28px 24px;
  border-radius: 28px;
  background: rgba(255, 255, 255, 0.08);
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.18);
  backdrop-filter: blur(18px);
}

.hero h1 {
  margin: 0 0 12px;
  font-size: clamp(2rem, 3vw, 3rem);
  line-height: 1.05;
}

.hero p {
  margin: 0;
  font-size: 1rem;
  max-width: 680px;
  margin-left: auto;
  margin-right: auto;
  color: #dbeafe;
}

.card {
  display: grid;
  gap: 24px;
}

.card-secondary {
  padding: 24px;
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.16);
}

.upload-section {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  justify-content: center;
  align-items: center;
  padding: 24px;
  border-radius: 24px;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.12);
}

.file-label {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 220px;
  padding: 14px 22px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.14);
  color: #eef2ff;
  cursor: pointer;
  border: 1px dashed rgba(255, 255, 255, 0.35);
  transition: background 0.2s ease, transform 0.2s ease;
}

.file-label:hover {
  background: rgba(255, 255, 255, 0.22);
  transform: translateY(-1px);
}

.file-label input {
  display: none;
}

.primary-button {
  border: none;
  border-radius: 16px;
  padding: 14px 30px;
  font-size: 1rem;
  font-weight: 600;
  color: #0f172a;
  background: #fcd34d;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  min-width: 200px;
}

.primary-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 16px 28px rgba(252, 211, 77, 0.24);
}

.primary-button:disabled {
  opacity: 0.65;
  cursor: not-allowed;
}

.analyze-button {
  display: block;
  margin: 22px auto 0;
  width: 100%;
  max-width: 320px;
}

.preview h2,
.result h2 {
  margin-top: 0;
  color: #f8fafc;
}

.preview img {
  display: block;
  width: 100%;
  max-width: 420px;
  margin: 18px auto 0;
  border-radius: 22px;
  border: 1px solid rgba(255, 255, 255, 0.16);
}

.result {
  color: #e2e8f0;
}

.result-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 18px;
  margin-top: 18px;
}

.label {
  margin: 0 0 8px;
  font-size: 0.95rem;
  color: #93c5fd;
}

.value {
  margin: 0;
  font-size: 1.2rem;
  font-weight: 700;
}

.probabilities {
  margin-top: 24px;
}

.probabilities h3 {
  margin-bottom: 12px;
  color: #e2e8f0;
}

.probabilities ul {
  padding-left: 20px;
  margin: 0;
  list-style: disc;
  color: #cbd5e1;
}

.probabilities li {
  margin-bottom: 8px;
}

@media (max-width: 620px) {
  .app {
    padding: 20px 16px 32px;
  }

  .upload-section {
    flex-direction: column;
  }

  .primary-button,
  .file-label {
    width: 100%;
  }
}
</style>
