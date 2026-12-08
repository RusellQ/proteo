<template>
  <div class="documentos-page">
    <header class="page-head">
      <div>
        <h1 class="page-title">Búsqueda global</h1>
        <p class="page-sub">Consulta documentos aprobados de todas las plantillas. Esta vista no modifica el acervo.</p>
      </div>
      <form class="head-controls" @submit.prevent="buscar">
        <div class="search-box">
          <span class="search-ico">⌕</span>
          <input
            v-model="palabraClave"
            type="search"
            placeholder="Buscar en el acervo"
            class="search-input"
            aria-label="Buscar"
          >
        </div>
        <button type="submit" class="btn-apply" :disabled="buscando">
          {{ buscando ? 'Buscando…' : 'Buscar' }}
        </button>
      </form>
    </header>

    <template v-if="resultados.length">
      <p class="results-count">
        {{ resultados.length }} documento{{ resultados.length === 1 ? '' : 's' }}
        <template v-if="terminoBuscado">
          para <strong>{{ terminoBuscado }}</strong>
        </template>
      </p>

      <div class="folders-grid">
        <details
          v-for="documento in paginatedResultados"
          :key="claveDocumento(documento)"
          class="folder"
        >
          <summary class="folder-cover">
            <span class="folder-tab" aria-hidden="true"></span>
            <div class="folder-cover-inner">
              <div class="folder-cover-top">
                <span class="exp-badge" :class="claseMedio(documento)">
                  <span class="exp-badge-dot"></span>
                  {{ etiquetaMedio(documento) }}
                </span>
                <span class="folder-chevron" aria-hidden="true"></span>
              </div>

              <div class="folder-cover-main">
                <span class="folder-icon" aria-hidden="true">
                  <template v-if="tieneRecurso(documento)">
                    <a
                      href="#"
                      class="media-thumb-link"
                      @click.prevent.stop="openFancybox(documento)"
                    >
                      <img
                        v-if="isImage(recursoDe(documento)[0])"
                        src="assets/8344917.png"
                        class="media-thumb"
                        alt="Imagen"
                      >
                      <img
                        v-else-if="isPDF(recursoDe(documento)[0])"
                        src="assets/icon-pdf.png"
                        class="media-thumb"
                        alt="Pdf"
                      >
                      <img
                        v-else-if="isAudio(recursoDe(documento)[0])"
                        src="assets/icon-audio.png"
                        class="media-thumb"
                        alt="Audio"
                      >
                      <img
                        v-else-if="isVideo(recursoDe(documento)[0])"
                        src="assets/icon-video.png"
                        class="media-thumb"
                        alt="Video"
                      >
                      <svg
                        v-else
                        viewBox="0 0 24 24"
                        width="26"
                        height="26"
                        fill="none"
                        stroke="currentColor"
                        stroke-width="1.7"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                      >
                        <path d="M3 7a2 2 0 0 1 2-2h4l2 2h8a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V7z" />
                      </svg>
                    </a>
                  </template>
                  <svg
                    v-else
                    viewBox="0 0 24 24"
                    width="26"
                    height="26"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.7"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path d="M3 7a2 2 0 0 1 2-2h4l2 2h8a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V7z" />
                  </svg>
                </span>
                <div class="folder-heading">
                  <h3 class="exp-title">{{ tituloDocumento(documento) }}</h3>
                  <p class="exp-path">{{ documento.tipo_coleccion }}</p>
                </div>
              </div>

              <div class="folder-cover-foot">
                <span
                  v-for="chip in chipsPortada(documento)"
                  :key="chip.name"
                  class="folder-chip"
                  :title="chip.name + ': ' + chip.value"
                >
                  {{ chip.name }}: {{ chip.value }}
                </span>
                <span class="folder-open-label">
                  <span class="lbl-closed">Abrir documento</span>
                  <span class="lbl-open">Cerrar documento</span>
                </span>
              </div>
            </div>
          </summary>

          <div class="folder-content">
            <div class="campos-head">
              <div class="exp-section-label campos-title">Datos del documento</div>
              <span class="campos-count">
                {{ camposDe(documento).length }} campo{{ camposDe(documento).length === 1 ? '' : 's' }}
              </span>
            </div>

            <div class="campos-grid">
              <article
                v-for="campo in camposDe(documento)"
                :key="campo"
                class="campo-card"
              >
                <div class="campo-card-top">
                  <span class="campo-name">{{ formatFieldName(campo) }}</span>
                </div>
                <span class="campo-value">{{ mostrarValor(documento[campo]) }}</span>
              </article>
            </div>

            <div v-if="tieneRecurso(documento)" class="recurso-block">
              <div class="exp-section-label">Recurso digital</div>
              <button
                type="button"
                class="btn-ghost"
                @click.stop="openFancybox(documento)"
              >
                Ver recurso ({{ recursoDe(documento).length }})
              </button>
            </div>
          </div>
        </details>
      </div>

      <nav v-if="totalPages > 1" aria-label="Paginación" class="pager">
        <button
          type="button"
          class="btn-ghost"
          :disabled="currentPage === 1"
          @click="changePage(currentPage - 1)"
        >
          ‹ Anterior
        </button>
        <button
          v-for="(page, index) in visiblePages"
          :key="page === '...' ? 'ellipsis-' + index : page"
          type="button"
          class="btn-ghost pager-num"
          :class="{ 'pager-on': currentPage === page, 'pager-ellipsis': page === '...' }"
          :disabled="page === '...'"
          @click="page !== '...' && changePage(page)"
        >
          {{ page }}
        </button>
        <button
          type="button"
          class="btn-ghost"
          :disabled="currentPage === totalPages"
          @click="changePage(currentPage + 1)"
        >
          Siguiente ›
        </button>
      </nav>
    </template>

    <div v-else-if="busquedaHecha" class="empty">
      <div class="empty-ico">▤</div>
      <p class="empty-title">No hay documentos que coincidan</p>
      <p class="empty-sub">Pruebe con otra palabra, un número o una fecha AAAA-MM-DD.</p>
    </div>

    <div v-else class="empty">
      <div class="empty-ico">⌕</div>
      <p class="empty-title">Busque en todo el acervo</p>
      <p class="empty-sub">Escriba un término para consultar documentos aprobados de todas las plantillas.</p>
    </div>
  </div>
</template>

<script>
import axios from 'axios';
import { Fancybox } from '@fancyapps/ui';
import '@fancyapps/ui/dist/fancybox/fancybox.css';

const CAMPOS_OCULTOS = ['_id', 'Recurso Digital', 'Recurso digital', 'tipo_coleccion'];

export default {
  data() {
    return {
      palabraClave: '',
      terminoBuscado: '',
      resultados: [],
      currentPage: 1,
      itemsPerPage: 6,
      buscando: false,
      busquedaHecha: false,
    };
  },
  computed: {
    paginatedResultados() {
      const start = (this.currentPage - 1) * this.itemsPerPage;
      return this.resultados.slice(start, start + this.itemsPerPage);
    },
    totalPages() {
      return Math.ceil(this.resultados.length / this.itemsPerPage);
    },
    visiblePages() {
      const total = this.totalPages;
      const current = this.currentPage;
      const delta = 2;

      if (total <= 7) {
        return Array.from({ length: total }, (_, i) => i + 1);
      }

      const pages = [1];
      const rangeStart = Math.max(2, current - delta);
      const rangeEnd = Math.min(total - 1, current + delta);

      if (rangeStart > 2) pages.push('...');
      for (let i = rangeStart; i <= rangeEnd; i++) pages.push(i);
      if (rangeEnd < total - 1) pages.push('...');
      pages.push(total);

      return pages;
    },
  },
  methods: {
    buscar() {
      this.buscando = true;
      axios.post('/searchAdmin', { palabra_clave: this.palabraClave })
        .then(response => {
          this.resultados = Array.isArray(response.data) ? response.data : [];
          this.terminoBuscado = this.palabraClave.trim();
          this.currentPage = 1;
          this.busquedaHecha = true;
        })
        .catch(error => {
          console.error('Error al realizar la búsqueda:', error);
          this.resultados = [];
          this.busquedaHecha = true;
        })
        .finally(() => {
          this.buscando = false;
        });
    },
    claveDocumento(documento) {
      const id = documento?._id?.$oid || documento?._id || '';
      return `${documento?.tipo_coleccion || ''}-${id}`;
    },
    camposDe(documento) {
      return Object.keys(documento || {}).filter(campo => !CAMPOS_OCULTOS.includes(campo));
    },
    recursoDe(documento) {
      const valor = documento?.['Recurso Digital'] ?? documento?.['Recurso digital'];
      if (!Array.isArray(valor)) return [];
      return valor.filter(archivo => typeof archivo === 'string' && archivo !== '');
    },
    tieneRecurso(documento) {
      return this.recursoDe(documento).length > 0;
    },
    mostrarValor(valor) {
      if (valor == null || valor === '') return '—';
      if (Array.isArray(valor)) return valor.length ? valor.join(', ') : '—';
      if (typeof valor === 'object') return '—';
      return valor;
    },
    formatFieldName(fieldName) {
      const fieldMap = {
        created_at: 'Fecha de creación',
        updated_at: 'Última actualización',
      };
      return fieldMap[fieldName] || String(fieldName).replace(/_/g, ' ').replace(/\w\S*/g, (word) => word.charAt(0).toUpperCase() + word.substr(1).toLowerCase());
    },
    tituloDocumento(documento) {
      const preferidos = [
        'Título', 'Título de expediente', 'Título del expediente',
        'Expediente', 'Nombre', 'Nomenclatura', 'Descripción',
      ];
      for (const campo of preferidos) {
        const valor = documento?.[campo];
        if (valor != null && valor !== '' && typeof valor !== 'object') return valor;
      }
      for (const campo of this.camposDe(documento)) {
        const valor = documento[campo];
        if (['created_at', 'updated_at'].includes(campo)) continue;
        if (valor != null && valor !== '' && typeof valor !== 'object') return valor;
      }
      return 'Documento';
    },
    chipsPortada(documento) {
      const preferidos = ['Fondo', 'Sección', 'Serie', 'Año', 'Número de expediente', 'Municipio_o_Estado'];
      const chips = [];
      for (const name of preferidos) {
        const valor = documento?.[name];
        if (valor != null && valor !== '' && typeof valor !== 'object') {
          chips.push({ name, value: valor });
        }
        if (chips.length >= 2) break;
      }
      if (!chips.length) {
        for (const name of this.camposDe(documento)) {
          if (['created_at', 'updated_at'].includes(name)) continue;
          const valor = documento?.[name];
          if (valor != null && valor !== '' && typeof valor !== 'object') {
            chips.push({ name, value: valor });
          }
          if (chips.length >= 2) break;
        }
      }
      return chips;
    },
    etiquetaMedio(documento) {
      if (!this.tieneRecurso(documento)) return 'Sin recurso';
      const archivo = this.recursoDe(documento)[0];
      if (this.isImage(archivo)) return 'Imagen';
      if (this.isPDF(archivo)) return 'PDF';
      if (this.isAudio(archivo)) return 'Audio';
      if (this.isVideo(archivo)) return 'Video';
      return 'Archivo';
    },
    claseMedio(documento) {
      if (!this.tieneRecurso(documento)) return 'badge-none';
      const archivo = this.recursoDe(documento)[0];
      if (this.isImage(archivo)) return 'badge-image';
      if (this.isPDF(archivo)) return 'badge-pdf';
      if (this.isAudio(archivo)) return 'badge-audio';
      if (this.isVideo(archivo)) return 'badge-video';
      return 'badge-file';
    },
    isImage(file) {
      return typeof file === 'string' && /\.(jpeg|jpg|png|gif|tiff)$/i.test(file);
    },
    isVideo(file) {
      return typeof file === 'string' && /\.(mp4|mov|avi)$/i.test(file);
    },
    isAudio(file) {
      return typeof file === 'string' && /\.(mp3|wav|ogg)$/i.test(file);
    },
    isPDF(file) {
      return typeof file === 'string' && /\.pdf$/i.test(file);
    },
    openFancybox(documento) {
      const archivos = this.recursoDe(documento);
      if (!archivos.length) return;
      const baseUrl = `${window.location.protocol}//${window.location.host}`;
      Fancybox.show(archivos.map(archivo => ({
        src: `${baseUrl}/storage/${archivo}`,
      })));
    },
    changePage(page) {
      if (page >= 1 && page <= this.totalPages) {
        this.currentPage = page;
      }
    },
  },
  mounted() {
    Fancybox.bind('[data-fancybox]');
  },
};
</script>

<style scoped>
.documentos-page {
  --bg: #f7f5f2;
  --surface: #ffffff;
  --ink: #3D3935;
  --ink-soft: #78736a;
  --line: #e4e0d8;
  --brand: #AB0A3D;
  --brand-dark: #440412;
  --brand-soft: #f7e5eb;
  --gold: #B68400;
  --stone: #B0ABA1;
  font-family: 'Montserrat', sans-serif;
  max-width: 1240px;
  margin: 0 auto;
  padding: 1.75rem 1rem 3rem;
  color: var(--ink);
}

.page-head {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: .5rem;
}
.page-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0 0 .25rem;
  letter-spacing: -.01em;
}
.page-sub { margin: 0; color: var(--ink-soft); font-size: .9rem; max-width: 36rem; }

.head-controls {
  display: flex;
  flex-wrap: wrap;
  gap: .75rem;
  align-items: center;
}
.search-box {
  position: relative;
  min-width: 240px;
}
.search-ico {
  position: absolute;
  left: .85rem;
  top: 50%;
  transform: translateY(-50%);
  color: var(--ink-soft);
  z-index: 1;
}
.search-input {
  width: 100%;
  border: 1px solid var(--line);
  border-radius: .6rem;
  background: var(--surface);
  padding: .55rem .75rem .55rem 2.1rem;
  font-size: .88rem;
  color: var(--ink);
  font-family: inherit;
}
.search-input:focus {
  outline: none;
  border-color: var(--brand);
}

.results-count {
  font-size: .8rem;
  color: var(--ink-soft);
  margin: 0 0 1.25rem;
}

.folders-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem 1.25rem;
  align-items: stretch;
}

.folder {
  --folder-accent: var(--brand);
  position: relative;
  margin-top: 14px;
  display: flex;
  flex-direction: column;
  height: 100%;
}
.folder-tab {
  position: absolute;
  top: -13px;
  left: 18px;
  width: 108px;
  height: 16px;
  background: var(--folder-accent);
  border-radius: .5rem .5rem 0 0;
  z-index: 0;
}
.folder-tab::after {
  content: "";
  position: absolute;
  right: -12px;
  bottom: 0;
  width: 14px;
  height: 100%;
  background: var(--folder-accent);
  transform: skewX(24deg);
  transform-origin: bottom left;
  border-radius: 0 .4rem 0 0;
}
.folder-cover {
  position: relative;
  z-index: 1;
  list-style: none;
  cursor: pointer;
  background: var(--surface);
  border: 1px solid var(--line);
  border-top: 3px solid var(--folder-accent);
  border-radius: .2rem .95rem .95rem .95rem;
  box-shadow: 0 6px 16px rgba(68, 4, 18, .06);
  transition: box-shadow .18s ease, transform .18s ease;
  display: flex;
  flex-direction: column;
  flex: 1 1 auto;
  min-height: 100%;
}
.folder-cover::-webkit-details-marker { display: none; }
.folder-cover:hover {
  box-shadow: 0 12px 26px rgba(68, 4, 18, .12);
  transform: translateY(-3px);
}
.folder[open] .folder-cover {
  border-radius: .2rem .95rem 0 0;
  box-shadow: 0 8px 18px rgba(68, 4, 18, .1);
  flex: none;
  min-height: 0;
}
.folder-cover-inner {
  padding: 1rem 1.15rem 1.1rem;
  display: flex;
  flex-direction: column;
  gap: .75rem;
  flex: 1;
  min-height: 11.5rem;
}
.folder-cover-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex: none;
}
.folder-chevron {
  width: 11px;
  height: 11px;
  border-right: 2px solid var(--ink-soft);
  border-bottom: 2px solid var(--ink-soft);
  transform: rotate(45deg);
  transition: transform .2s ease;
}
.folder[open] .folder-chevron {
  transform: rotate(-135deg);
  border-color: var(--folder-accent);
}
.folder-cover-main {
  display: flex;
  align-items: flex-start;
  gap: .7rem;
  flex: 1 1 auto;
  min-height: 0;
}
.folder-icon {
  flex: none;
  display: grid;
  place-items: center;
  width: 42px;
  height: 42px;
  border-radius: .6rem;
  color: var(--folder-accent);
  background: color-mix(in srgb, var(--folder-accent) 12%, #fff);
  overflow: hidden;
}
.media-thumb-link {
  display: grid;
  place-items: center;
  width: 100%;
  height: 100%;
}
.media-thumb {
  width: 28px;
  height: 28px;
  object-fit: contain;
}
.folder-heading { min-width: 0; flex: 1; }
.folder-cover-foot {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: .4rem;
  border-top: 1px dashed var(--line);
  padding-top: .7rem;
  margin-top: auto;
  flex: none;
}
.folder-chip {
  font-size: .7rem;
  font-weight: 600;
  color: var(--ink-soft);
  background: var(--bg);
  border: 1px solid var(--line);
  border-radius: .5rem;
  padding: .2rem .5rem;
  max-width: 46%;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.folder-open-label {
  margin-left: auto;
  font-size: .74rem;
  font-weight: 700;
  color: var(--folder-accent);
}
.folder-open-label .lbl-open { display: none; }
.folder[open] .folder-open-label .lbl-closed { display: none; }
.folder[open] .folder-open-label .lbl-open { display: inline; }
.folder-content {
  position: relative;
  z-index: 1;
  background: var(--surface);
  border: 1px solid var(--line);
  border-top: none;
  border-radius: 0 0 .95rem .95rem;
  padding: 1.1rem 1.15rem 1.25rem;
  box-shadow: 0 12px 26px rgba(68, 4, 18, .1);
  animation: folder-reveal .22s ease;
}
@keyframes folder-reveal {
  from { opacity: 0; transform: translateY(-6px); }
  to { opacity: 1; transform: translateY(0); }
}
@media (min-width: 720px) {
  .folder[open] { grid-column: 1 / -1; }
}

.exp-badge {
  --badge-color: var(--brand);
  display: inline-flex;
  align-items: center;
  gap: .4rem;
  font-size: .72rem;
  font-weight: 700;
  color: var(--badge-color);
  background: color-mix(in srgb, var(--badge-color) 12%, #fff);
  border-radius: 1rem;
  padding: .25rem .65rem;
}
.exp-badge-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--badge-color);
}
.badge-pdf { --badge-color: #AB0A3D; }
.badge-image { --badge-color: #B68400; }
.badge-audio { --badge-color: #6B675F; }
.badge-video { --badge-color: #440412; }
.badge-file { --badge-color: #3D3935; }
.badge-none { --badge-color: #B0ABA1; }

.exp-title {
  font-size: 1.05rem;
  font-weight: 700;
  margin: 0 0 .25rem;
  line-height: 1.3;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  overflow: hidden;
  min-height: calc(1.05rem * 1.3 * 2);
}
.exp-path {
  font-size: .78rem;
  color: var(--ink-soft);
  margin: 0;
  line-height: 1.4;
}
.exp-section-label {
  font-size: .72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: .03em;
  color: var(--ink-soft);
  margin: 0 0 .5rem;
}
.campos-head {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  justify-content: space-between;
  gap: .5rem;
  margin-bottom: .85rem;
  border-top: 1px solid var(--line);
  padding-top: .75rem;
}
.campos-title { margin: 0; }
.campos-count {
  font-size: .74rem;
  font-weight: 700;
  color: var(--brand);
  background: var(--brand-soft);
  border-radius: 1rem;
  padding: .2rem .65rem;
}
.campos-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: .65rem;
}
.campo-card {
  background: var(--bg);
  border: 1px solid var(--line);
  border-radius: .7rem;
  padding: .7rem .8rem;
  display: flex;
  flex-direction: column;
  gap: .35rem;
  min-width: 0;
}
.campo-name {
  font-size: .72rem;
  font-weight: 700;
  color: var(--ink-soft);
  text-transform: uppercase;
  letter-spacing: .02em;
}
.campo-value {
  font-size: .88rem;
  font-weight: 600;
  color: var(--ink);
  overflow-wrap: break-word;
}
.recurso-block {
  margin-top: 1rem;
  padding-top: .75rem;
  border-top: 1px dashed var(--line);
}
.btn-apply {
  border: none;
  background: var(--brand);
  color: #fff;
  font-size: .82rem;
  font-weight: 600;
  padding: .55rem 1rem;
  border-radius: .55rem;
  cursor: pointer;
  font-family: inherit;
}
.btn-apply:hover { background: var(--brand-dark); }
.btn-apply:disabled { opacity: .6; cursor: not-allowed; }
.btn-ghost {
  border: 1px solid var(--line);
  background: #fff;
  color: var(--ink);
  font-size: .82rem;
  font-weight: 600;
  padding: .5rem 1rem;
  border-radius: .55rem;
  cursor: pointer;
  font-family: inherit;
}
.btn-ghost:hover:not(:disabled) { background: #f5f7fb; border-color: var(--brand); }
.btn-ghost:disabled { opacity: .45; cursor: not-allowed; }

.empty { text-align: center; padding: 3.5rem 1rem; }
.empty-ico { font-size: 2.5rem; color: var(--stone); margin-bottom: .5rem; }
.empty-title { font-weight: 600; margin: 0 0 .25rem; }
.empty-sub { color: var(--ink-soft); font-size: .85rem; margin: 0; }

.pager {
  margin-top: 2rem;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-wrap: wrap;
  gap: .5rem;
}
.pager-num { min-width: 2.25rem; padding: .45rem .55rem; }
.pager-on {
  background: var(--brand) !important;
  color: #fff !important;
  border-color: var(--brand) !important;
}
.pager-ellipsis {
  border: none !important;
  background: transparent !important;
  pointer-events: none;
}
</style>
