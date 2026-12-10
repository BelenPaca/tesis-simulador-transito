<template>
  <div class="app-layout" :class="{ 'dark-theme': isDarkMode }">
    
    <!-- Custom Delete Single Modal -->
    <transition name="fade">
      <div v-if="showDeleteModal" class="modal-overlay delete-modal-overlay" @click.self="showDeleteModal = false">
        <div class="modal-box">
          <div class="modal-icon">🗑️</div>
          <h3>¿Eliminar conversación?</h3>
          <p>Esta acción no se puede deshacer y se eliminará esta consulta del historial.</p>
          <div class="modal-actions">
            <button class="btn-cancel" :disabled="isDeletingSingle" @click="showDeleteModal = false">Cancelar</button>
            <button class="btn-confirm" :disabled="isDeletingSingle" @click="confirmDelete">
              {{ isDeletingSingle ? 'Eliminando...' : 'Sí, eliminar' }}
            </button>
          </div>
        </div>
      </div>
    </transition>

    <!-- Custom Delete All History Modal -->
    <transition name="fade">
      <div v-if="showConfirmClearAllModal" class="modal-overlay delete-modal-overlay" @click.self="showConfirmClearAllModal = false">
        <div class="modal-box">
          <div class="modal-icon">⚠️</div>
          <h3>¿Eliminar todo el historial?</h3>
          <p>Se borrarán de forma definitiva todas las consultas y conversaciones registradas.</p>
          <div class="modal-actions">
            <button class="btn-cancel" :disabled="isClearingHistory" @click="showConfirmClearAllModal = false">Cancelar</button>
            <button class="btn-confirm" :disabled="isClearingHistory" @click="confirmClearAllHistory">
              {{ isClearingHistory ? 'Eliminando historial...' : 'Sí, borrar todo' }}
            </button>
          </div>
        </div>
      </div>
    </transition>

    <!-- 1. Modal Separado: Actividad (Estilo Gemini) -->
    <transition name="fade">
      <div v-if="showActivityModal" class="modal-overlay" @click.self="showActivityModal = false">
        <div class="modal-box gemini-settings-modal" style="max-width: 560px;">
          <div class="gemini-modal-top">
            <div class="gemini-modal-title">
              <h3>Actividad de TransiAI</h3>
            </div>
            <button class="gemini-close-x" @click="showActivityModal = false">✕</button>
          </div>

          <div class="gemini-settings-content">
            <div class="gemini-card">
              <div class="gemini-card-header">
                <span class="gemini-card-icon">🕒</span>
                <div>
                  <h4>Mantén la actividad</h4>
                  <p>Guardar tu actividad te permite retomar las conversaciones donde las dejaste y respalda las consultas.</p>
                </div>
              </div>
              <div class="gemini-activity-actions">
                <div class="gemini-activity-meta">
                  <span> Control de privacidad de sesión</span>
                </div>
                <button class="gemini-delete-activity-btn" @click="showConfirmClearAllModal = true">
                  Borrar actividad
                </button>
              </div>
            </div>

            <div class="activity-section-title">
              <span>Consultas registradas</span>
              <span style="font-size: 11px; color: var(--text-secondary);">({{ allConvsList.length }} chats)</span>
            </div>

            <div class="activity-list">
              <div v-if="allConvsList.length === 0" style="text-align: center; color: var(--text-secondary); padding: 20px; font-size: 13px;">
                No hay actividad reciente registrada en la vista.
              </div>
              <div v-for="conv in allConvsList" :key="conv.id" class="activity-item" :class="{ 'is-deleting-item': deletingConvId === conv.id }">
                <div class="activity-item-header">
                  <span style="font-size: 12px; color: #0db37b; font-weight: 600;">TransiAI</span>
                  <div class="has-custom-tooltip">
                    <button class="activity-del-btn" :disabled="deletingConvId === conv.id" @click.stop="deleteActivityConversation(conv.id)" aria-label="Eliminar consulta">
                      <span v-if="deletingConvId === conv.id" class="deleting-spinner-mini"></span>
                      <span v-else>✕</span>
                    </button>
                    <div class="custom-tooltip-pill tooltip-left">
                      {{ deletingConvId === conv.id ? 'Eliminando...' : 'Eliminar consulta' }}
                    </div>
                  </div>
                </div>
                <div class="activity-item-query">
                  <span v-if="deletingConvId === conv.id" class="deleting-tag">Eliminando...</span>
                  {{ conv.title || 'Consulta de tránsito' }}
                </div>
                <div class="activity-item-footer">
                  <span>🕒 {{ formatActivityTime(conv.createdAt) }}</span>
                  <span>•</span>
                  <span>Detalles</span>
                </div>
              </div>
            </div>
          </div>

          <div class="gemini-modal-bottom-actions">
            <button class="btn-primary-green" @click="showActivityModal = false">
              Cerrar
            </button>
          </div>
        </div>
      </div>
    </transition>

    <!-- 2. Modal Separado: Información del Modelo -->
    <transition name="fade">
      <div v-if="showModelModal" class="modal-overlay" @click.self="showModelModal = false">
        <div class="modal-box gemini-settings-modal" style="max-width: 660px;">
          <div class="gemini-modal-top">
            <div class="gemini-modal-title">
              <h3>Información del Modelo de IA</h3>
            </div>
            <button class="gemini-close-x" @click="showModelModal = false">✕</button>
          </div>

          <div class="gemini-settings-content">
            <!-- Tarjeta 1: Motor LLM -->
            <div class="gemini-card">
              <div class="gemini-card-header">
                <div>
                  <h4>Motor de Lenguaje (LLM)</h4>
                  <p>Inferencia avanzada en tiempo real con Google Gemini</p>
                </div>
              </div>
              <div class="model-badge-container">
                <span class="model-badge-name">{{ selectedModel }}</span>
                <span class="model-badge-status">● En línea</span>
              </div>
              <p style="font-size: 13px; color: var(--text-secondary); line-height: 1.6; margin: 0;">
                Implementa <strong>{{ formatModelDisplayName(selectedModel) }}</strong>, un modelo multimodal de última generación optimizado para entregar respuestas con latencia reducida, alta comprensión de lenguaje natural y procesamiento contextual especializado.
              </p>
            </div>

            <!-- Tarjeta 2: Arquitectura RAG -->
            <div class="gemini-card">
              <div class="gemini-card-header">
                <div>
                  <h4>Arquitectura RAG (Generación Aumentada por Recuperación)</h4>
                  <p>Fundamentación jurídica exacta sin alucinaciones</p>
                </div>
              </div>
              <p style="font-size: 13px; color: var(--text-secondary); line-height: 1.6; margin-bottom: 12px;">
                Para garantizar que el modelo no invente leyes ni cometa errores normativos, el sistema aplica un flujo RAG de 4 fases:
              </p>
              <div class="rag-flow-steps">
                <div class="rag-step-item">
                  <span class="rag-step-num">1</span>
                  <div><strong>Consulta del Usuario:</strong> El sistema procesa la consulta y genera un embedding vectorial matemático semántico {{ isCloudEnvironment ? 'mediante Google GenAI Embeddings (en la nube).' : 'mediante ONNX Runtime (384 dim).' }}</div>
                </div>
                <div class="rag-step-item">
                  <span class="rag-step-num">2</span>
                  <div><strong>Recuperación en Qdrant:</strong> Busca en la base de datos vectorial los fragmentos de leyes más similares por distancia coseno.</div>
                </div>
                <div class="rag-step-item">
                  <span class="rag-step-num">3</span>
                  <div><strong>Inyección de Contexto:</strong> Ensambla los artículos legales pertinentes directamente en el prompt del sistema.</div>
                </div>
                <div class="rag-step-item">
                  <span class="rag-step-num">4</span>
                  <div><strong>Respuesta con Rigor Legal:</strong> Gemini genera una explicación detallada citando artículos del COIP y LOTTTSV con su análisis de gravedad.</div>
                </div>
              </div>
            </div>

            <!-- Tarjeta 3: Stack Tecnológico -->
            <div class="gemini-card">
              <div class="gemini-card-header">
                <div>
                  <h4>Infraestructura y Persistencia</h4>
                  <p>{{ isCloudEnvironment ? 'Despliegue de alta disponibilidad en la nube (Render + Cloudflare)' : 'Orquestación en backend y almacenamiento seguro' }}</p>
                </div>
              </div>
              <div class="gemini-info-row">
                <span>Orquestador Backend:</span>
                <strong>{{ isCloudEnvironment ? 'Render Cloud (Spring Boot 4 + Spring AI / Java 25)' : 'Spring Boot 4 + Spring AI (Java 25)' }}</strong>
              </div>
              <div class="gemini-info-row">
                <span>Motor de Embeddings:</span>
                <strong>{{ isCloudEnvironment ? 'Google Gemini Embeddings (gemini-embedding-001 - Cloud API)' : 'ONNX Runtime (384 dim)' }}</strong>
              </div>
              <div class="gemini-info-row">
                <span>Base de Datos Vectorial:</span>
                <strong>{{ isCloudEnvironment ? 'Qdrant Cloud Cluster (gRPC TLS)' : 'Qdrant Vector DB (Contenedor Podman)' }}</strong>
              </div>
              <div class="gemini-info-row">
                <span>Base de Datos Relacional:</span>
                <strong>{{ isCloudEnvironment ? 'Neon PostgreSQL (Cloud Serverless)' : 'PostgreSQL (Contenedor Podman)' }}</strong>
              </div>
              <div class="gemini-info-row">
                <span>Streaming de Tokens:</span>
                <strong>Server-Sent Events (SSE en tiempo real)</strong>
              </div>
            </div>
          </div>

          <div class="gemini-modal-bottom-actions">
            <button class="btn-primary-green" @click="showModelModal = false">
              Entendido
            </button>
          </div>
        </div>
      </div>
    </transition>

    <!-- 3. Modal Separado: Marco Legal -->
    <transition name="fade">
      <div v-if="showLegalModal" class="modal-overlay" @click.self="showLegalModal = false">
        <div class="modal-box gemini-settings-modal" style="max-width: 660px;">
          <div class="gemini-modal-top">
            <div class="gemini-modal-title">
              <h3>Marco Legal de Tránsito</h3>
            </div>
            <button class="gemini-close-x" @click="showLegalModal = false">✕</button>
          </div>

          <div class="gemini-settings-content">
            <div class="gemini-card">
              <div class="gemini-card-header">
                <div>
                  <h4>Leyes y Reglamentos Integrados</h4>
                  <p>Normativas ecuatorianas indexadas en la base vectorial para resolver dudas jurídicas</p>
                </div>
              </div>
              <ul class="legal-framework-list">
                <li><strong>COIP:</strong> Código Orgánico Integral Penal (Infracciones y Delitos de Tránsito)</li>
                <li><strong>LOTTTSV:</strong> Ley Orgánica de Transporte Terrestre, Tránsito y Seguridad Vial</li>
                <li><strong>Reglamento:</strong> Reglamento General para la aplicación de la LOTTTSV</li>
                <li><strong>Código del Trabajo:</strong> Indemnizaciones por accidentes laborales y fallecimiento</li>
                <li><strong>COGEP:</strong> Código Orgánico General de Procesos</li>
                <li><strong>Constitución:</strong> Constitución de la República del Ecuador</li>
              </ul>
            </div>
          </div>

          <div class="gemini-modal-bottom-actions">
            <button class="btn-primary-green" @click="showLegalModal = false">
              Entendido
            </button>
          </div>
        </div>
      </div>
    </transition>

    <!-- 4. Modal de Éxito: Check Verde estilo TransiAI -->
    <transition name="fade">
      <div v-if="showSuccessClearModal" class="modal-overlay" @click.self="dismissSuccessClearModal">
        <div class="modal-box gemini-success-modal">
          <button class="gemini-modal-close-icon" @click="dismissSuccessClearModal" aria-label="Cerrar">✕</button>
          <div class="gemini-success-check-circle">✓</div>
          <h3 style="font-size: 20px; font-weight: 700; margin-bottom: 8px;">Eliminación completada</h3>
          <p style="font-size: 13.5px; color: var(--text-secondary); line-height: 1.5; margin-bottom: 20px;">
            La actividad seleccionada se ha eliminado de tu historial permanentemente.
          </p>
          <div class="gemini-modal-footer-row">
            <label class="gemini-checkbox-label">
              <input type="checkbox" v-model="dontShowDeleteNoticeAgain" />
              <span>No volver a mostrar en 30 días</span>
            </label>
            <button class="gemini-blue-btn" @click="dismissSuccessClearModal">
              Entendido
            </button>
          </div>
        </div>
      </div>
    </transition>

    <!-- 5. Modal de Inicio de Sesión TransiAI -->
    <transition name="fade">
      <div v-if="showLoginModal" class="modal-overlay" @click.self="showLoginModal = false">
        <div class="modal-box login-transiai-modal">
          <button class="login-modal-close-x" @click="showLoginModal = false" aria-label="Cerrar">✕</button>
          
          <div class="login-modal-header">
            <div class="login-brand-icon">
              <img :src="carrosLogo" alt="TransiAI" />
            </div>
            <h3>Iniciar sesión en TransiAI</h3>
            <p>Accede a consultas sobre multas, sanciones y leyes de tránsito en Ecuador.</p>
          </div>

          <div class="login-modal-body">
            <!-- Contenedor del Botón Oficial de Google Identity Services -->
            <div id="g_id_signin_container" class="google-btn-wrapper"></div>
          </div>

          <div class="login-modal-footer">
            <button class="btn-continue-as-guest" @click="showLoginModal = false">
              Continuar como invitado
            </button>
          </div>
        </div>
      </div>
    </transition>

    <!-- Mobile Drawer Backdrop Overlay -->
    <transition name="fade">
      <div v-if="isMobileSidebarOpen || isMobileWidgetsOpen" class="mobile-drawer-overlay" @click="closeMobileDrawers"></div>
    </transition>

    <!-- ══════════ LEFT COLUMN (Sidebar) ══════════ -->
    <aside class="sidebar" :class="{ 'mobile-open': isMobileSidebarOpen, 'is-collapsed': isSidebarCollapsed }">
      <div class="brand-header">
        <div class="brand-header-info" @click="goToHome" style="cursor: pointer;">
          <div class="has-custom-tooltip">
            <div class="brand-icon">
              <img :src="carrosLogo" alt="Logo" style="width: 28px; height: auto;" />
            </div>
            <div class="custom-tooltip-pill tooltip-bottom">
              Volver al inicio
            </div>
          </div>
          <div class="brand-text">
            <span class="brand-subtitle">ASISTENTE</span>
            <span class="brand-title">TransiAI</span>
            <span class="brand-slogan">Información que te mueve <span class="dot"></span></span>
          </div>
        </div>
        <div class="has-custom-tooltip desktop-only">
          <button class="sidebar-collapse-btn" @click="toggleSidebar" aria-label="Ocultar menú lateral">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <rect width="18" height="18" x="3" y="3" rx="3" />
              <path d="M9 3v18" />
            </svg>
          </button>
          <div class="custom-tooltip-pill tooltip-bottom">
            Ocultar menú lateral
          </div>
        </div>
        <button class="mobile-drawer-close-btn" @click="isMobileSidebarOpen = false" title="Cerrar menú">✕</button>
      </div>

      <button class="new-chat-btn" @click="newConversation">
        + Nuevo chat
      </button>

      <div class="nav-menu">
        <div class="recent-chats-header">
          Recientes
        </div>
        
        <!-- Conversation List with Gemini Slider & Hover Tooltip -->
        <div class="conversations-list">
          <div v-if="conversations.length === 0" style="padding: 14px 10px; font-size: 12px; color: #64748b; text-align: center;">
            No hay conversaciones recientes
          </div>
          <div v-for="conv in conversations" :key="conv.id"
               class="conv-item"
               :class="{ active: conv.id === activeConversationId, 'is-deleting-item': deletingConvId === conv.id }"
               @click="selectConversation(conv.id)">
            <span class="conv-title"
                  @mouseenter="onConvMouseEnter($event, conv.title)"
                  @mouseleave="onConvMouseLeave">
              <span v-if="deletingConvId === conv.id" class="deleting-tag">Eliminando...</span>
              {{ conv.title || 'Consulta de tránsito' }}
            </span>
            <div class="has-custom-tooltip">
              <button class="conv-del-btn"
                      :disabled="deletingConvId === conv.id"
                      @click.stop="deleteSidebarConversation(conv.id)"
                      @mouseenter="onConvMouseLeave"
                      aria-label="Eliminar consulta">
                <span v-if="deletingConvId === conv.id" class="deleting-spinner-mini"></span>
                <span v-else>✕</span>
              </button>
              <div class="custom-tooltip-pill tooltip-top align-right">
                {{ deletingConvId === conv.id ? 'Eliminando...' : 'Eliminar de recientes' }}
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Bottom left: Settings, Return home, and footer -->
      <div class="sidebar-footer">
        <div class="settings-anchor" ref="settingsAnchorRef">
          <div class="sidebar-footer-row">
            <div class="settings-gear-container" :class="{ 'menu-open': showSettingsMenu }">
              <button class="settings-gear-circle-btn" :class="{ active: showSettingsMenu }" @click.stop="toggleSettingsMenu($event)" aria-label="Ajustes">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="12" cy="12" r="3"></circle>
                  <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"></path>
                </svg>
              </button>
              <div class="settings-tooltip-pill">
                Ajustes
              </div>
            </div>
          </div>
        </div>

        <div class="footer-text">
          Hecho para una movilidad<br>más segura y eficiente 💚
        </div>
      </div>

      <!-- Gemini Floating Tooltip on Hover for History items -->
      <transition name="fade">
        <div v-if="hoveredConvTitle && !isMobileSidebarOpen"
             class="conv-floating-tooltip"
             :style="{ top: `${hoveredTooltipTop}px` }">
          {{ hoveredConvTitle }}
        </div>
      </transition>
    </aside>

    <!-- ══════════ MAIN CHAT AREA (CENTER PANEL) ══════════ -->
    <main class="main-content">
      <div class="top-bar">
        <div class="top-bar-left">
          <div class="left-nav-stack">
            <div class="nav-pill-wrapper sidebar-toggle-wrapper">
              <button class="nav-pill-btn sidebar-toggle-btn" @click="toggleSidebar" aria-label="Historial de conversaciones">
                <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <rect width="18" height="18" x="3" y="3" rx="3" />
                  <path d="M9 3v18" />
                </svg>
                <span class="nav-pill-label">Historial</span>
              </button>
            </div>
            <div class="nav-pill-wrapper">
              <button class="nav-pill-btn normativa-toggle-btn" @click="toggleRightPanel('legal')" aria-label="Normativa legal">
                <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"></path>
                  <path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"></path>
                </svg>
                <span class="nav-pill-label">Normativa legal</span>
              </button>
            </div>
          </div>
          <div class="mobile-brand-info" @click="goToHome" title="Ir al Inicio">
            <img :src="carrosLogo" alt="Logo" class="mobile-brand-logo" />
            <span class="mobile-brand-title">TransiAI</span>
          </div>
        </div>

        <div class="top-bar-right">
          <!-- Si NO ha iniciado sesión: Botón Iniciar sesión con estilo TransiAI -->
          <div v-if="!currentUser" class="header-auth-container">
            <button class="btn-login-header" @click="openLoginModal">
              <span>Iniciar sesión</span>
            </button>
          </div>

          <!-- Si SÍ ha iniciado sesión: Foto real de Google + Nombre + Dropdown -->
          <div v-else class="user-profile-logged" @click.stop="showUserMenu = !showUserMenu">
            <img v-if="currentUser.picture" :src="currentUser.picture" alt="Avatar" class="user-avatar-img" />
            <div v-else class="user-avatar-initial">{{ (currentUser.name || 'U')[0] }}</div>
            <span class="user-display-name">{{ currentUser.name }}</span>
            <span class="user-dropdown-caret">▾</span>

            <!-- Dropdown Menu de Usuario -->
            <transition name="fade">
              <div v-if="showUserMenu" class="user-dropdown-menu">
                <div class="user-dropdown-info">
                  <div class="ud-name">{{ currentUser.name }}</div>
                  <div class="ud-email">{{ currentUser.email }}</div>
                </div>
                <div class="user-dropdown-divider"></div>
                <button class="user-dropdown-item logout" @click.stop="logoutUser">
                  Cerrar sesión
                </button>
              </div>
            </transition>
          </div>
        </div>
      </div>

      <!-- Franja temporal de encuesta de evaluación (cambiar SHOW_SURVEY_BANNER a false al terminar pruebas) -->
      <div v-if="SHOW_SURVEY_BANNER && !surveyBannerDismissed" class="survey-banner">
        <div class="survey-banner-inner">
          <span class="survey-banner-text">
            ¿Ya probaste <strong>TransiAI</strong>?<span class="survey-banner-extra"> Tu opinión nos ayuda a mejorar</span>
          </span>
          <a
            :href="SURVEY_URL"
            target="_blank"
            rel="noopener noreferrer"
            class="survey-banner-btn"
            @click="onSurveyLinkClick"
          >
            <span>Responder encuesta</span>
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
              <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
              <polyline points="15 3 21 3 21 9"></polyline>
              <line x1="10" y1="14" x2="21" y2="3"></line>
            </svg>
          </a>
          <button class="survey-banner-close" @click="surveyBannerDismissed = true" aria-label="Ocultar aviso de encuesta" title="Ocultar">✕</button>
        </div>
      </div>

      <div class="chat-area" ref="chatArea" @click="handleChatAreaClick" @mouseover="handleChatAreaHover">
        
        <!-- Welcome Screen -->
        <div v-if="currentMessages.length === 0 && !isStreaming" class="welcome-container" :class="{ 'chat-reset-flash': isResettingChat }">
          <div class="welcome-banner">
            <div class="welcome-text">
              <h2>¡Bienvenido a <span>TransiAI</span>, tu guía legal de tránsito!</h2>
              <p>Realiza consultas normativas, tipifica infracciones y analiza informes periciales con base en la legislación ecuatoriana vigente.</p>
            </div>
            <!-- Foto del robot comentada temporalmente para previsualizar centrada sin la foto -->
            <!--
            <div class="welcome-robot">
              <img :src="robotLogo" alt="Robot TransiAI" class="robot-avatar-img" />
            </div>
            -->
          </div>
          
          <div class="suggestions-container">
            <button class="sug-btn sug-blue" @click="onSuggestionClick(0)">
              <span class="sug-icon">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="12" cy="12" r="9"></circle>
                  <path d="M12 3v18M3 12h18"></path>
                </svg>
              </span>
              <span class="sug-text">{{ suggestedQuestions[0] }}</span>
              <span class="sug-arrow">></span>
            </button>
            <button class="sug-btn sug-green" @click="onSuggestionClick(1)">
              <span class="sug-icon">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <rect x="3" y="4" width="18" height="16" rx="3"></rect>
                  <circle cx="9" cy="10" r="2"></circle>
                  <line x1="15" y1="8" x2="17" y2="8"></line>
                  <line x1="15" y1="12" x2="17" y2="12"></line>
                  <line x1="7" y1="16" x2="17" y2="16"></line>
                </svg>
              </span>
              <span class="sug-text">{{ suggestedQuestions[1] }}</span>
              <span class="sug-arrow">></span>
            </button>
            <button class="sug-btn sug-purple" @click="onSuggestionClick(2)">
              <span class="sug-icon">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M21.44 11.05l-9.19 9.19a6 6 0 0 1-8.49-8.49l9.19-9.19a4 4 0 0 1 5.66 5.66l-9.2 9.19a2 2 0 0 1-2.83-2.83l8.49-8.48"></path>
                </svg>
              </span>
              <span class="sug-text">
                {{ suggestedQuestions[2] }}
                <span class="sug-badge-attach">Adjuntar archivo</span>
              </span>
              <span class="sug-arrow">></span>
            </button>
          </div>
        </div>

        <!-- Messages List -->
        <div class="chat-messages" v-if="currentMessages.length > 0 || isStreaming">
          <div v-for="(msg, idx) in currentMessages" :key="idx" class="message-wrapper">
            <div class="message" :class="[msg.role, { 'is-editing-message': editingMessageIdx === idx }]">
              <div class="message-bubble" :class="{ 'is-editing': editingMessageIdx === idx }">
                <div v-if="msg.attachedFile" class="message-attached-file">
                  <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
                    <polyline points="14 2 14 8 20 8"></polyline>
                  </svg>
                  <span>{{ msg.attachedFile.name }}</span>
                </div>

                <!-- Modo Lectura Normal -->
                <div v-if="editingMessageIdx !== idx" v-html="formatMessage(msg.content, msg.role)"></div>

                <!-- Modo Edición In-Place (en el mismo mensaje del usuario) -->
                <div v-else class="inplace-edit-wrapper">
                  <textarea
                    ref="inplaceTextareaRef"
                    v-model="editingMessageText"
                    class="inplace-edit-textarea"
                    rows="2"
                    placeholder="Edita tu pregunta..."
                    @input="adjustInplaceTextareaHeight"
                    @keydown.enter.exact.prevent="submitUpdatedMessage(idx)"
                    @keydown.esc="cancelEditingUserMessage"
                  ></textarea>
                  <div class="inplace-edit-actions">
                    <button type="button" class="btn-edit-cancel" @click="cancelEditingUserMessage">
                      Cancelar
                    </button>
                    <button type="button" class="btn-edit-submit" :disabled="!editingMessageText.trim() || isStreaming" @click="submitUpdatedMessage(idx)">
                      Actualizar
                    </button>
                  </div>
                </div>

                <!-- Botón de reintento si hubo intermitencia de red -->
                <div v-if="msg.isError && msg.retryPrompt && !isStreaming" class="retry-action-wrapper">
                  <button type="button" class="btn-retry-chat" @click="retryMessage(msg.retryPrompt)">
                    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                      <path d="M21 2v6h-6"></path>
                      <path d="M3 12a9 9 0 0 1 15-6.7L21 8"></path>
                      <path d="M3 22v-6h6"></path>
                      <path d="M21 12a9 9 0 0 1-15 6.7L3 16"></path>
                    </svg>
                    <span>Reintentar respuesta</span>
                  </button>
                </div>

                <!-- Resumen de artículos analizados al pie del mensaje -->
                <div v-if="msg.role === 'assistant' && getAnalyzedCount(msg.content) > 0" class="gemini-sources-bar">
                  <span class="gemini-sources-count">
                    {{ getAnalyzedCount(msg.content) }} {{ getAnalyzedCount(msg.content) === 1 ? 'artículo analizado' : 'artículos analizados' }} del marco legal consultado
                  </span>
                </div>
              </div>

              <!-- Botones de Acción (Copiar / Editar) estilo Gemini (se ocultan si este mensaje está en edición) -->
              <div v-if="editingMessageIdx !== idx" class="message-actions-toolbar" :class="msg.role">
                <div class="msg-action-btn-wrapper has-custom-tooltip" :class="{ 'is-active-tooltip': copiedMessageIdx === idx }">
                  <button class="msg-action-btn" @click="copyMessageText(msg.content, idx)" :aria-label="copiedMessageIdx === idx ? 'Copiado' : (msg.role === 'user' ? 'Copiar texto' : 'Copiar respuesta')">
                    <svg v-if="copiedMessageIdx !== idx" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <rect x="8" y="8" width="12" height="12" rx="2.5"></rect>
                      <path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"></path>
                    </svg>
                    <svg v-else width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#10b981" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                      <polyline points="20 6 9 17 4 12"></polyline>
                    </svg>
                  </button>
                  <div class="custom-tooltip-pill tooltip-top">
                    {{ copiedMessageIdx === idx ? 'Copiado' : (msg.role === 'user' ? 'Copiar texto' : 'Copiar respuesta') }}
                  </div>
                </div>

                <div v-if="msg.role === 'user'" class="msg-action-btn-wrapper has-custom-tooltip">
                  <button class="msg-action-btn" @click.stop="startEditingUserMessage(msg, idx)" aria-label="Editar pregunta">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <path d="M17 3a2.85 2.85 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5Z"></path>
                      <path d="m15 5 4 4"></path>
                    </svg>
                  </button>
                  <div class="custom-tooltip-pill tooltip-top">
                    Editar pregunta
                  </div>
                </div>
              </div>
            </div>
            
            <!-- INFRACTION ANALYZER -->
            <transition name="fade">
              <div v-if="msg.role === 'assistant' && getInfractionData(msg.content)" class="infraction-card">
                
                <div class="infraction-header">
                  ⚖️ ANALIZADOR DE INFRACCIONES
                </div>

                <div class="infraction-top-centered">
                  <div class="gauge-container">
                    <!-- Advanced SVG-like Gauge -->
                    <div class="gauge-meter">
                      <div class="gauge-arcs">
                        <div class="gauge-arc arc-green"></div>
                        <div class="gauge-arc arc-orange"></div>
                        <div class="gauge-arc arc-red"></div>
                      </div>
                      <div class="gauge-needle" :style="{ transform: getNeedleAngle(getInfractionData(msg.content).gravedad) }">
                        <div class="needle-base"></div>
                      </div>
                    </div>

                    <div class="gauge-value" :class="getGravityClass(getInfractionData(msg.content).gravedad)">
                      {{ getInfractionData(msg.content).gravedad }}
                    </div>
                    <div class="gauge-subtitle">Nivel de gravedad</div>
                  </div>
                </div>

                <div class="infraction-grid-2">
                  <div class="ig-item">
                    <span class="ig-label">Contexto detectado</span>
                    <span class="ig-value normal" style="font-size: 14px;">{{ getInfractionData(msg.content).contexto }}</span>
                  </div>
                  <div class="ig-item">
                    <span class="ig-label">Base Legal Principal</span>
                    <span class="ig-value blue" style="font-size: 14px;">{{ getInfractionData(msg.content).baseLegal }}</span>
                  </div>
                </div>
                
                <div class="infraction-details">
                  <div class="detail-box box-info" v-if="getInfractionData(msg.content).puntosClave && getInfractionData(msg.content).puntosClave.length > 0">
                    <h4>ℹ️ Puntos Claves</h4>
                    <ul>
                      <li v-for="(pt, i) in getInfractionData(msg.content).puntosClave" :key="i">{{ pt }}</li>
                    </ul>
                  </div>
                  <div class="detail-box box-cons" v-if="getInfractionData(msg.content).consecuencias && getInfractionData(msg.content).consecuencias.length > 0">
                    <h4>⚠️ Consecuencias Posibles</h4>
                    <ul>
                      <li v-for="(pt, i) in getInfractionData(msg.content).consecuencias" :key="i">{{ pt }}</li>
                    </ul>
                  </div>
                  <div class="detail-box box-reco" v-if="getInfractionData(msg.content).recomendaciones && getInfractionData(msg.content).recomendaciones.length > 0">
                    <h4>🛡️ Recomendaciones</h4>
                    <ul>
                      <li v-for="(pt, i) in getInfractionData(msg.content).recomendaciones" :key="i">{{ pt }}</li>
                    </ul>
                  </div>
                </div>
              </div>
            </transition>
          </div>
          
          <!-- Streaming Message with Typewriter Cursor -->
          <div v-if="isStreaming" class="message-wrapper">
            <div class="message assistant">
               <div class="message-bubble">
                 <span v-html="formatMessage(streamingContent, 'assistant', true)"></span>
                 <span class="streaming-cursor" v-if="isStreaming"></span>
                 <div class="typing-indicator" v-if="!streamingContent">
                   <span class="dot"></span>
                   <span class="dot"></span>
                   <span class="dot"></span>
                 </div>
               </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Floating Guest 3-Response Prompt Pill Banner (Estilo ChatGPT / TransiAI) -->
      <transition name="fade">
        <div v-if="showGuestBanner && !currentUser" class="guest-prompt-banner">
          <div class="guest-prompt-content">
            <span class="guest-prompt-text">Obtén respuestas más detalladas, análisis de leyes de tránsito y más.</span>
          </div>
          <div class="guest-prompt-actions">
            <button class="btn-login-header" @click="openLoginModal">
              <span>Iniciar sesión</span>
            </button>
            <button class="btn-banner-dismiss" @click="dismissGuestBanner" title="Cerrar y seguir chateando">✕</button>
          </div>
        </div>
      </transition>

      <!-- Input Area -->
      <div class="input-area">
        <div class="input-container">
          <!-- Attached File Chip (Estilo Gemini con diseño TransiAI) -->
          <transition name="fade">
            <div v-if="attachedFile" class="attached-file-chip" :class="attachedFile.status">
              <div class="file-chip-info">
                <div class="file-chip-icon">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
                    <polyline points="14 2 14 8 20 8"></polyline>
                    <line x1="16" y1="13" x2="8" y2="13"></line>
                    <line x1="16" y1="17" x2="8" y2="17"></line>
                    <polyline points="10 9 9 9 8 9"></polyline>
                  </svg>
                </div>
                <div class="file-chip-text">
                  <span class="file-chip-name" :title="attachedFile.name">{{ attachedFile.name }}</span>
                  <span class="file-chip-status-label">{{ attachedFile.message }}</span>
                </div>
              </div>

              <div class="file-chip-actions">
                <div v-if="attachedFile.status === 'uploading'" class="file-chip-spinner" title="Adjuntando documento..."></div>
                <span v-else-if="attachedFile.status === 'success'" class="file-chip-check">✓</span>
                <span v-else-if="attachedFile.status === 'error'" class="file-chip-error">⚠️</span>
                <button type="button" class="file-chip-close" @click="removeAttachedFile" title="Quitar archivo">✕</button>
              </div>
            </div>
          </transition>

          <div class="input-row">
            <input
                type="file"
                ref="fileInputRef"
                style="display: none;"
                accept=".pdf,.txt,.docx,.doc,.rtf,.csv"
                @change="handleFileUpload"
            />
            <div class="has-custom-tooltip">
              <button
                  class="upload-btn"
                  @click="$refs.fileInputRef.click()"
                  :disabled="isUploading || isStreaming"
                  aria-label="Adjuntar documento"
                  type="button"
              >
                <svg v-if="!isUploading" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M21.44 11.05l-9.19 9.19a6 6 0 0 1-8.49-8.49l9.19-9.19a4 4 0 0 1 5.66 5.66l-9.2 9.19a2 2 0 0 1-2.83-2.83l8.49-8.48"></path>
                </svg>
                <div v-else class="file-chip-spinner" style="border-top-color: #3b82f6;"></div>
              </button>
              <div class="custom-tooltip-pill tooltip-top align-left">
                Adjuntar documento
              </div>
            </div>
            <textarea
                ref="inputTextarea"
                v-model="inputMessage"
                :placeholder="isUploading ? 'Adjuntando documento, espere un momento por favor...' : 'Escribe tu pregunta sobre tránsito o adjunta un documento...'"
                @input="adjustTextareaHeight"
                @keydown.enter.exact.prevent="!isUploading && sendMessage()"
                :disabled="isStreaming || isUploading"
                rows="1"
            ></textarea>
            <div class="has-custom-tooltip">
              <button class="send-btn" @click="sendMessage" :disabled="!inputMessage.trim() || isStreaming || isUploading" aria-label="Enviar mensaje">
                ➤
              </button>
              <div class="custom-tooltip-pill tooltip-top align-right" v-if="inputMessage.trim() && !isStreaming && !isUploading">
                Enviar mensaje
              </div>
              <div class="custom-tooltip-pill tooltip-top align-right" v-else-if="isUploading">
                Adjuntando documento...
              </div>
            </div>
          </div>
        </div>
        <div class="input-footer-row">
          <div class="input-inline-settings">
            <div class="settings-gear-container" :class="{ 'menu-open': showSettingsMenu }">
              <button class="settings-gear-circle-btn inline-settings-btn" :class="{ active: showSettingsMenu }" @click.stop="toggleSettingsMenu($event)" aria-label="Ajustes">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="12" cy="12" r="3"></circle>
                  <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"></path>
                </svg>
              </button>
              <div class="settings-tooltip-pill">
                Ajustes
              </div>
            </div>
          </div>
          <div class="disclaimer">
            Información generada por IA.
          </div>
        </div>
      </div>
    </main>

    <!-- ══════════ RIGHT PANEL (SLIDE-OVER DRAWER) ══════════ -->
    <aside class="right-panel" :class="{ 'is-open': isRightPanelOpen }">
      <div class="right-panel-header">
        <div class="right-panel-title">
          <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"></path>
            <path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"></path>
          </svg>
          <h3>Normativa Oficial Vigente</h3>
        </div>
        <button class="panel-close-btn" @click="closeRightPanel" title="Cerrar panel">✕</button>
      </div>

      <div class="right-panel-body">
        <!-- 6 Cuerpos Legales Oficiales de Tránsito en Ecuador -->
        <div class="widget-card legal-card">
          <div class="widget-title">
            <span>Corpus Legal Oficial</span>
            <span class="legal-badge">6 Leyes</span>
          </div>
          <p class="legal-intro-text">
            Enlaces a las fuentes oficiales públicas y gratuitas del Estado ecuatoriano que integran el corpus legal de TransiAI:
          </p>

          <div class="legal-links-list">
            <!-- 1. COIP -->
            <a href="/normativa/coip.pdf" target="_blank" rel="noopener noreferrer" class="legal-link-item">
              <div class="legal-item-info">
                <strong>COIP</strong>
                <span>Código Orgánico Integral Penal (Texto Oficial Completo)</span>
              </div>
              <span class="legal-arrow">↗</span>
            </a>

            <!-- 2. LOTTTSV -->
            <a href="/normativa/lotttsv.pdf" target="_blank" rel="noopener noreferrer" class="legal-link-item">
              <div class="legal-item-info">
                <strong>LOTTTSV</strong>
                <span>Ley Orgánica de Transporte Terrestre y Tránsito</span>
              </div>
              <span class="legal-arrow">↗</span>
            </a>

            <!-- 3. Reglamento LOTTTSV -->
            <a href="/normativa/reglamento_lotttsv.pdf" target="_blank" rel="noopener noreferrer" class="legal-link-item">
              <div class="legal-item-info">
                <strong>Reglamento LOTTTSV</strong>
                <span>Reglamento General de Tránsito y Seguridad Vial</span>
              </div>
              <span class="legal-arrow">↗</span>
            </a>

            <!-- 4. Código del Trabajo -->
            <a href="/normativa/codigo_trabajo.pdf" target="_blank" rel="noopener noreferrer" class="legal-link-item">
              <div class="legal-item-info">
                <strong>Código del Trabajo</strong>
                <span>Indemnizaciones y accidentes laborales en tránsito</span>
              </div>
              <span class="legal-arrow">↗</span>
            </a>

            <!-- 5. Constitución -->
            <a href="/normativa/constitucion.pdf" target="_blank" rel="noopener noreferrer" class="legal-link-item">
              <div class="legal-item-info">
                <strong>Constitución (CRE)</strong>
                <span>Derecho a la movilidad, debido proceso y seguridad vial</span>
              </div>
              <span class="legal-arrow">↗</span>
            </a>

            <!-- 6. COGEP -->
            <a href="/normativa/cogep.pdf" target="_blank" rel="noopener noreferrer" class="legal-link-item">
              <div class="legal-item-info">
                <strong>COGEP</strong>
                <span>Código Orgánico General de Procesos</span>
              </div>
              <span class="legal-arrow">↗</span>
            </a>
          </div>

          <div class="legal-footer-note">
            Acceso público libre y gratuito garantizado por las entidades oficiales del Ecuador (ANT, Asamblea Nacional, Ministerio del Trabajo).
          </div>
        </div>
      </div>
    </aside>

    <!-- Backdrop overlay para panel lateral derecho -->
    <transition name="fade">
      <div v-if="isRightPanelOpen" class="panel-backdrop-overlay" @click="closeRightPanel"></div>
    </transition>

    <!-- Tuerca flotante en esquina inferior izquierda cuando el historial está cerrado (Estilo Gemini) -->
    <div v-if="!isRightPanelOpen" class="floating-settings-anchor">
      <div class="settings-gear-container" :class="{ 'menu-open': showSettingsMenu }">
        <button class="settings-gear-circle-btn floating-settings-btn" :class="{ active: showSettingsMenu }" @click.stop="toggleSettingsMenu($event)" aria-label="Ajustes">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="3"></circle>
            <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"></path>
          </svg>
        </button>
        <div class="settings-tooltip-pill">
          Ajustes
        </div>
      </div>
    </div>

    <!-- Popover único global de Ajustes (funciona con historial abierto o cerrado sin recortes) -->
    <transition name="pop-up">
      <div v-if="showSettingsMenu" ref="settingsMenuRef" class="gemini-popover-menu gemini-popover-fixed" :style="settingsMenuStyle" @click.stop @mouseleave="showThemeSubmenu = false">
        <!-- Item 1: Actividad -->
        <div class="gemini-menu-item" @click="openActivityModal" @mouseenter="showThemeSubmenu = false">
          <span class="menu-icon-svg">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="12" cy="12" r="10"></circle>
              <polyline points="12 6 12 12 16 14"></polyline>
            </svg>
          </span>
          <span class="menu-label">Actividad</span>
        </div>

        <!-- Item 2: Tema -->
        <div class="gemini-menu-item has-submenu" @click.stop="showThemeSubmenu = !showThemeSubmenu" @mouseenter="showThemeSubmenu = true" @mouseleave="showThemeSubmenu = false">
          <div class="menu-item-row">
            <span class="menu-icon-svg">
              <svg v-if="!isDarkMode" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <circle cx="12" cy="12" r="5"></circle>
                <line x1="12" y1="1" x2="12" y2="3"></line>
                <line x1="12" y1="21" x2="12" y2="23"></line>
                <line x1="4.22" y1="4.22" x2="5.64" y2="5.64"></line>
                <line x1="18.36" y1="18.36" x2="19.78" y2="19.78"></line>
                <line x1="1" y1="12" x2="3" y2="12"></line>
                <line x1="21" y1="12" x2="23" y2="12"></line>
                <line x1="4.22" y1="19.78" x2="5.64" y2="18.36"></line>
                <line x1="18.36" y1="5.64" x2="19.78" y2="4.22"></line>
              </svg>
              <svg v-else width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path>
              </svg>
            </span>
            <span class="menu-label">Tema</span>
            <span class="menu-badge-val">{{ isDarkMode ? 'Oscuro' : 'Claro' }}</span>
            <span class="menu-arrow" :class="{ 'is-open': showThemeSubmenu }">▶</span>
          </div>
          <!-- Submenú de Tema -->
          <transition name="fade">
            <div v-if="showThemeSubmenu" class="gemini-submenu" @click.stop>
              <div class="gemini-submenu-item" :class="{ 'is-selected': !isDarkMode }" @click="isDarkMode = false; showThemeSubmenu = false">
                <span style="display:flex; align-items:center; gap:6px;">
                  <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <circle cx="12" cy="12" r="5"></circle>
                    <line x1="12" y1="1" x2="12" y2="3"></line>
                    <line x1="12" y1="21" x2="12" y2="23"></line>
                    <line x1="4.22" y1="4.22" x2="5.64" y2="5.64"></line>
                    <line x1="18.36" y1="18.36" x2="19.78" y2="19.78"></line>
                    <line x1="1" y1="12" x2="3" y2="12"></line>
                    <line x1="21" y1="12" x2="23" y2="12"></line>
                    <line x1="4.22" y1="19.78" x2="5.64" y2="18.36"></line>
                    <line x1="18.36" y1="5.64" x2="19.78" y2="4.22"></line>
                  </svg>
                  Claro
                </span>
                <span v-if="!isDarkMode" class="check-mark">✓</span>
              </div>
              <div class="gemini-submenu-item" :class="{ 'is-selected': isDarkMode }" @click="isDarkMode = true; showThemeSubmenu = false">
                <span style="display:flex; align-items:center; gap:6px;">
                  <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path>
                  </svg>
                  Oscuro
                </span>
                <span v-if="isDarkMode" class="check-mark">✓</span>
              </div>
            </div>
          </transition>
        </div>

        <!-- Item 3: Información del Modelo -->
        <div class="gemini-menu-item" @click="openModelModal" @mouseenter="showThemeSubmenu = false">
          <span class="menu-icon-svg">
            <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <rect x="4" y="4" width="16" height="16" rx="2"></rect>
              <rect x="9" y="9" width="6" height="6"></rect>
              <line x1="9" y1="1" x2="9" y2="4"></line>
              <line x1="15" y1="1" x2="15" y2="4"></line>
              <line x1="9" y1="20" x2="9" y2="23"></line>
              <line x1="15" y1="20" x2="15" y2="23"></line>
              <line x1="20" y1="9" x2="23" y2="9"></line>
              <line x1="20" y1="14" x2="23" y2="14"></line>
              <line x1="1" y1="9" x2="4" y2="9"></line>
              <line x1="1" y1="14" x2="4" y2="14"></line>
            </svg>
          </span>
          <span class="menu-label">Información del Modelo</span>
        </div>

        <div class="gemini-menu-divider"></div>

        <!-- Item 4: Ubicación y Clima Único -->
        <div class="gemini-menu-item location-item" @click="fetchWeather" @mouseenter="showThemeSubmenu = false" title="Clic para actualizar clima y ubicación">
          <span class="location-dot">●</span>
          <div class="location-text-col">
            <span class="location-name">
              {{ weatherData ? Math.round(weatherData.temperature) + '°C · ' : '' }}{{ weatherLocationName }}
            </span>
            <span class="location-sub">{{ weatherCondition.label || 'Detectado vía IP / GPS' }}</span>
          </div>
        </div>
      </div>
    </transition>

    <!-- Tarjeta Pop-up Flotante Temporal de Encuesta (no bloquea pantalla; 1 sola vez tras la 1.ª respuesta) -->
    <transition name="pop-up">
      <div v-if="SHOW_SURVEY_BANNER && showSurveyToast && !showGuestBanner" class="survey-toast-popup" role="dialog" aria-label="Encuesta de evaluación TransiAI">
        <div class="survey-toast-header">
          <div class="survey-toast-title-row">
            <span class="survey-toast-icon">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M9 11l3 3L22 4"></path>
                <path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11"></path>
              </svg>
            </span>
            <strong>¿Qué te pareció TransiAI?</strong>
          </div>
          <button class="survey-toast-close" @click="dismissSurveyToast" aria-label="Cerrar aviso" title="Cerrar">✕</button>
        </div>
        <p class="survey-toast-desc">
          Tu opinión toma menos de 1 minuto y es clave para evaluar este proyecto de tesis.
        </p>
        <div class="survey-toast-actions">
          <a
            :href="SURVEY_URL"
            target="_blank"
            rel="noopener noreferrer"
            class="survey-toast-cta"
            @click="onSurveyLinkClick"
          >
            <span>Responder encuesta</span>
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
              <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
              <polyline points="15 3 21 3 21 9"></polyline>
              <line x1="10" y1="14" x2="21" y2="3"></line>
            </svg>
          </a>
          <button type="button" class="survey-toast-later" @click="dismissSurveyToast">
            Seguir probando
          </button>
        </div>
      </div>
    </transition>

  </div>
</template>

<script>
import { ref, computed, onMounted, onBeforeUnmount, nextTick } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { API_BASE_URL, GOOGLE_CLIENT_ID } from '../config.js';
import carrosLogo from '../assets/carros.png';
import clipIcon from '../assets/clip.png';
import robotLogo from '../assets/robot_transiai.png';

const WMO_LABELS = {
  0: 'Despejado', 1: 'Mayormente despejado', 2: 'Parcialmente nublado', 3: 'Nublado',
  45: 'Niebla', 48: 'Niebla helada',
  51: 'Llovizna ligera', 53: 'Llovizna moderada', 55: 'Llovizna densa',
  61: 'Lluvia ligera', 63: 'Lluvia moderada', 65: 'Lluvia fuerte',
  71: 'Nieve ligera', 73: 'Nieve moderada', 75: 'Nieve fuerte', 77: 'Granizo fino',
  80: 'Chubascos ligeros', 81: 'Chubascos moderados', 82: 'Chubascos fuertes',
  85: 'Granizada ligera', 86: 'Granizada fuerte',
  95: 'Tormenta eléctrica', 96: 'Tormenta con granizo', 99: 'Tormenta con granizo'
};

export default {
  name: 'App',
  setup() {
    const route = useRoute();
    const router = useRouter();

    // ─── AUTHENTICATION & GUEST SESSION ──────────────────────────────────────
    const currentUser = ref(null);
    try {
      const savedUser = localStorage.getItem('transiai_user');
      if (savedUser) currentUser.value = JSON.parse(savedUser);
    } catch (e) {}

    let storedGuestId = localStorage.getItem('transiai_guest_id');
    if (!storedGuestId) {
      storedGuestId = 'guest_' + Math.random().toString(36).substring(2, 10);
      localStorage.setItem('transiai_guest_id', storedGuestId);
    }
    const guestId = ref(storedGuestId);
    const currentUserId = computed(() => currentUser.value?.email || guestId.value);

    const guestResponsesCount = ref(parseInt(localStorage.getItem('transiai_guest_count') || '0', 10));
    const showGuestBanner = ref(false);
    const guestBannerDismissed = ref(false);
    const showLoginModal = ref(false);
    const showUserMenu = ref(false);

    const conversations = ref([]);
    const allConvsList = ref([]);
    const activeConversationId = ref(null);
    const localMessages = ref({}); 
    const inputMessage = ref('');
    const isStreaming = ref(false);
    const streamingContent = ref('');
    const chatArea = ref(null);
    const inputTextarea = ref(null);
    const isResettingChat = ref(false);
    const showSettingsMenu = ref(false);
    const showThemeSubmenu = ref(false);
    const showActivityModal = ref(false);
    const showModelModal = ref(false);
    const showLegalModal = ref(false);
    const showSuccessClearModal = ref(false);
    const settingsAnchorRef = ref(null);
    const settingsMenuRef = ref(null);
    const settingsMenuStyle = ref({ left: '22px', bottom: '72px' });

    function toggleSettingsMenu(event) {
      if (showSettingsMenu.value) {
        showSettingsMenu.value = false;
        showThemeSubmenu.value = false;
        return;
      }
      const btn = event && event.currentTarget;
      if (btn && typeof window !== 'undefined') {
        const rect = btn.getBoundingClientRect();
        const left = Math.max(12, Math.min(rect.left, window.innerWidth - 260));
        const bottom = Math.max(16, window.innerHeight - rect.top + 10);
        settingsMenuStyle.value = { left: `${left}px`, bottom: `${bottom}px` };
      }
      showThemeSubmenu.value = false;
      showSettingsMenu.value = true;
    }
    const selectedModel = ref('gemini-3.5-flash-lite');
    const configuredModel = ref('gemini-3.5-flash-lite');
    const fallbackModels = ref(['gemini-3.5-flash-lite', 'gemini-3.6-flash', 'gemini-3.1-flash-lite']);
    const isFallbackActive = ref(false);

    function formatModelDisplayName(modelId) {
      if (!modelId) return 'Gemini Flash Lite';
      return String(modelId)
        .split('-')
        .map(part => part ? part.charAt(0).toUpperCase() + part.slice(1) : '')
        .join(' ');
    }

    async function loadModelInfo() {
      try {
        const res = await fetch(`${API_BASE_URL}/api/model-info`);
        if (!res.ok) return;
        const data = await res.json();
        if (data.configuredModel) configuredModel.value = data.configuredModel;
        if (data.activeModel) selectedModel.value = data.activeModel;
        if (Array.isArray(data.fallbackModels) && data.fallbackModels.length > 0) {
          fallbackModels.value = data.fallbackModels;
        }
        isFallbackActive.value = Boolean(data.isFallbackActive);
      } catch (e) {
        // Silencioso: conserva el modelo por defecto si aún no responde el backend
      }
    }

    function formatSseErrorMessage(rawData) {
      let code = '';
      let rawText = '';
      if (rawData) {
        try {
          const parsed = JSON.parse(rawData);
          code = String(parsed.code || '').trim();
          rawText = String(parsed.message || rawData);
        } catch (e) {
          rawText = String(rawData);
        }
      }
      if (!code || code === 'UNKNOWN') {
        const match = rawText.match(/\b(400|401|403|404|408|429|500|502|503|504)\b/);
        if (match) code = match[1];
      }
      const lower = rawText.toLowerCase();
      if (code === '503' || lower.includes('high demand') || lower.includes('overloaded') || lower.includes('unavailable')) {
        return '⚠️ **Alta demanda en el modelo de IA (Error 503):** Los servidores de Google presentan saturación temporal en este momento. Intenta nuevamente en unos segundos.';
      }
      if (code === '429' || lower.includes('quota') || lower.includes('resource_exhausted') || lower.includes('rate limit')) {
        return '⚠️ **Límite de consultas alcanzado (Error 429):** Se alcanzó la cuota temporal de peticiones del modelo de IA. Espera un momento e inténtalo de nuevo.';
      }
      if (code === '404' || lower.includes('not found')) {
        return '⚠️ **Modelo no disponible (Error 404):** El modelo de IA configurado no se encuentra disponible temporalmente.';
      }
      if (code === '401' || code === '403' || lower.includes('api key') || lower.includes('permission')) {
        return `⚠️ **Error de autenticación con el proveedor de IA (Error ${code || '403'}):** Verifica la clave o los permisos del servicio.`;
      }
      if (code === '500' || code === '502' || code === '504' || code === '408' || lower.includes('timeout')) {
        return `⚠️ **Interrupción temporal del servidor (Error ${code || '504'}):** El servidor tardó demasiado en responder o presentó un fallo momentáneo. Intenta nuevamente.`;
      }
      if (code) {
        return `⚠️ **No se pudo completar la consulta (Error ${code}):** Ocurrió una intermitencia con el servicio de IA. Por favor intenta nuevamente.`;
      }
      return '⚠️ **Intermitencia al procesar la respuesta:** No se pudo completar la consulta en este momento. Por favor intenta nuevamente.';
    }

    function closeAllCitationPopovers() {
      if (typeof document === 'undefined') return;
      document.querySelectorAll('.gemini-inline-cite-wrapper.cite-open, .gemini-source-pill.cite-open').forEach((el) => {
        el.classList.remove('cite-open');
      });
    }

    function handleChatAreaHover(event) {
      if (typeof window === 'undefined' || window.innerWidth <= 768) return;
      const wrapper = event.target && event.target.closest && event.target.closest('.gemini-inline-cite-wrapper, .gemini-source-pill');
      if (!wrapper) return;
      const rect = wrapper.getBoundingClientRect();
      if (rect.left + 296 > window.innerWidth - 16) {
        wrapper.classList.add('popover-align-right');
      } else {
        wrapper.classList.remove('popover-align-right');
      }
    }

    function handleChatAreaClick(event) {
      const wrapper = event.target && event.target.closest && event.target.closest('.gemini-inline-cite-wrapper, .gemini-source-pill');
      if (!wrapper) {
        closeAllCitationPopovers();
        return;
      }
      if (event.target.closest && event.target.closest('.gemini-tooltip-popover')) {
        return;
      }
      if (typeof window !== 'undefined' && window.innerWidth <= 768) {
        event.stopPropagation();
        const wasOpen = wrapper.classList.contains('cite-open');
        closeAllCitationPopovers();
        if (!wasOpen) {
          wrapper.classList.add('cite-open');
        }
      }
    }

    function handleGlobalPointerDown(event) {
      if (showSettingsMenu.value) {
        const clickedInsideMenu = settingsMenuRef.value && settingsMenuRef.value.contains(event.target);
        const clickedGear = event.target && event.target.closest && event.target.closest('.settings-gear-circle-btn');
        if (!clickedInsideMenu && !clickedGear) {
          showSettingsMenu.value = false;
          showThemeSubmenu.value = false;
        }
      }
      if (showUserMenu.value && event.target && !event.target.closest('.user-profile-logged')) {
        showUserMenu.value = false;
      }
      if (event.target && event.target.closest && !event.target.closest('.gemini-inline-cite-wrapper, .gemini-source-pill')) {
        closeAllCitationPopovers();
      }
    }

    function handleGlobalKeyDown(event) {
      if (event.key === 'Escape') {
        showSettingsMenu.value = false;
        showThemeSubmenu.value = false;
        showUserMenu.value = false;
        showSurveyToast.value = false;
        closeAllCitationPopovers();
      }
    }
    const SHOW_SURVEY_BANNER = true;
    const SURVEY_URL = 'https://docs.google.com/forms/d/e/1FAIpQLSdhkK6EXH6a6t-1qUBGkQroA1mn4ZcPFZ-7rs3Ss3XOqICh7w/viewform';
    const surveyBannerDismissed = ref(false);
    const surveyCompletedResponses = ref(0);
    const surveyReappearedOnce = ref(false);
    const surveyClicked = ref(false);
    const showSurveyToast = ref(false);
    const surveyToastShownOnce = ref(false);
    let surveyToastTimer = null;

    function onSurveyLinkClick() {
      surveyClicked.value = true;
      showSurveyToast.value = false;
    }

    function dismissSurveyToast() {
      showSurveyToast.value = false;
    }
    const isCloudEnvironment = computed(() => {
      if (typeof window === 'undefined') return false;
      const host = window.location.hostname;
      return host.includes('workers.dev') ||
             host.includes('pages.dev') ||
             API_BASE_URL.includes('onrender.com') ||
             (!import.meta.env.DEV && !host.includes('localhost') && !host.includes('127.0.0.1'));
    });
    const weatherData = ref(null);
    const weatherLocationName = ref('Detectando...');
    const isLocatingWeather = ref(false);
    const trafficAlerts = ref([]);
    const isDarkMode = ref(false);
    const isMobileSidebarOpen = ref(false);
    const isMobileWidgetsOpen = ref(false);
    const isSidebarCollapsed = ref(false);
    const isRightPanelOpen = ref(false);
    const rightPanelTab = ref('all');
    const isDeletingSingle = ref(false);
    const deletingConvId = ref(null);

    function toggleSidebar() {
      showSettingsMenu.value = false;
      showThemeSubmenu.value = false;
      if (typeof window !== 'undefined' && window.innerWidth <= 1024) {
        isMobileSidebarOpen.value = !isMobileSidebarOpen.value;
      } else {
        isSidebarCollapsed.value = !isSidebarCollapsed.value;
      }
    }

    function toggleRightPanel(tab = 'all') {
      showSettingsMenu.value = false;
      showThemeSubmenu.value = false;
      rightPanelTab.value = tab;
      isRightPanelOpen.value = !isRightPanelOpen.value;
    }

    function closeRightPanel() {
      isRightPanelOpen.value = false;
    }

    function closeMobileDrawers() {
      isMobileSidebarOpen.value = false;
      isMobileWidgetsOpen.value = false;
      isRightPanelOpen.value = false;
    }

    function getWeatherCondition(code, isDay = 1) {
      if (code === undefined || code === null) return { label: 'Sin datos', emoji: '🌡️' };
      
      const label = WMO_LABELS[code] || 'Clima variable';
      let emoji = '🌡️';

      if (code === 0) emoji = isDay ? '☀️' : '🌙';
      else if (code === 1) emoji = isDay ? '🌤️' : '🌙';
      else if (code === 2) emoji = isDay ? '⛅' : '☁️';
      else if (code === 3) emoji = '☁️';
      else if (code === 45 || code === 48) emoji = '🌫️';
      else if (code >= 51 && code <= 57) emoji = isDay ? '🌦️' : '🌧️';
      else if (code >= 61 && code <= 67) emoji = '🌧️';
      else if (code >= 71 && code <= 77) emoji = '❄️';
      else if (code >= 80 && code <= 82) emoji = isDay ? '🌦️' : '🌧️';
      else if (code >= 85 && code <= 86) emoji = '🌨️';
      else if (code >= 95 && code <= 99) emoji = '⛈️';

      const customLabel = (!isDay && code <= 1) ? 'Noche despejada' : (!isDay && code === 2) ? 'Noche parcialmente nublada' : label;

      return { label: customLabel, emoji };
    }

    const weatherCondition = computed(() => {
      if (!weatherData.value || weatherData.value.weathercode === undefined) {
        return { label: 'Sin datos', emoji: '🌡️' };
      }
      // Detección automática del ciclo día/noche de la ubicación
      let isDay = weatherData.value.is_day;
      if (isDay === undefined) {
        const currentHour = new Date().getHours();
        isDay = (currentHour >= 6 && currentHour < 18.5) ? 1 : 0;
      }
      return getWeatherCondition(weatherData.value.weathercode, isDay);
    });
    
    // Modal state
    const showDeleteModal = ref(false);
    const showConfirmClearAllModal = ref(false);
    const isClearingHistory = ref(false);
    const convToDelete = ref(null);

    const suggestedQuestions = [
      "¿Se permite el uso de láminas polarizadas u oscurecidas en vehículos particulares?",
      "¿Cuáles son las sanciones y pérdida de puntos por conducir con la licencia caducada?",
      "Según los hechos de este documento adjunto, ¿qué infracciones y sanciones aplican?"
    ];

    function onSuggestionClick(idx) {
      if (idx === 2) {
        if (attachedFile.value && attachedFile.value.status === 'success') {
          sendSuggestion(suggestedQuestions[2]);
          return;
        }
        inputMessage.value = suggestedQuestions[2];
        if (fileInputRef.value) {
          fileInputRef.value.click();
        }
        nextTick(() => {
          if (inputTextarea.value) {
            inputTextarea.value.focus();
            adjustTextareaHeight();
          }
        });
      } else {
        sendSuggestion(suggestedQuestions[idx]);
      }
    }

    const currentMessages = computed(() => {
      if (!activeConversationId.value) return [];
      return localMessages.value[activeConversationId.value] || [];
    });

    function openLoginModal() {
      showLoginModal.value = true;
      nextTick(() => {
        initGoogleAuth();
      });
    }

    function dismissGuestBanner() {
      showGuestBanner.value = false;
      guestBannerDismissed.value = true;
    }

    function decodeJwt(token) {
      try {
        const base64Url = token.split('.')[1];
        const base64 = base64Url.replace(/-/g, '+').replace(/_/g, '/');
        const jsonPayload = decodeURIComponent(atob(base64).split('').map(function(c) {
          return '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2);
        }).join(''));
        return JSON.parse(jsonPayload);
      } catch (e) {
        return null;
      }
    }

    async function handleGoogleLoginCallback(response) {
      if (response && response.credential) {
        const payload = decodeJwt(response.credential);
        if (payload) {
          currentUser.value = {
            name: payload.name || payload.given_name || 'Usuario',
            email: payload.email,
            picture: payload.picture
          };
          localStorage.setItem('transiai_user', JSON.stringify(currentUser.value));
          showLoginModal.value = false;
          showGuestBanner.value = false;

          // Si el invitado tenía un chat activo con mensajes, migrarlo a su cuenta de Google
          if (activeConversationId.value && (localMessages.value[activeConversationId.value]?.length > 0)) {
            try {
              await fetch(`${API_BASE_URL}/api/conversations/${activeConversationId.value}/assign-user`, {
                method: 'PUT',
                headers: {
                  'X-User-Id': currentUser.value.email
                }
              });
            } catch (err) {
              console.warn('Error al migrar conversación activa:', err);
            }
          }

          await loadConversations();
        }
      }
    }

    function initGoogleAuth() {
      if (typeof window !== 'undefined' && window.google && window.google.accounts && window.google.accounts.id) {
        try {
          window.google.accounts.id.initialize({
            client_id: GOOGLE_CLIENT_ID,
            callback: handleGoogleLoginCallback,
            auto_select: false
          });
          const btnContainer = document.getElementById('g_id_signin_container');
          if (btnContainer) {
            btnContainer.innerHTML = '';
            window.google.accounts.id.renderButton(btnContainer, {
              theme: isDarkMode.value ? 'filled_black' : 'outline',
              size: 'large',
              text: 'continue_with',
              shape: 'pill',
              locale: 'es'
            });
          }
        } catch (err) {
          console.warn('Error inicializando Google Auth:', err);
        }
      }
    }

    function logoutUser() {
      currentUser.value = null;
      localStorage.removeItem('transiai_user');
      showUserMenu.value = false;

      // 1. Generar nuevo ID de invitado fresco y limpiar el anterior
      localStorage.removeItem('transiai_guest_id');
      const freshGuestId = 'guest_' + Math.random().toString(36).substring(2, 10);
      localStorage.setItem('transiai_guest_id', freshGuestId);
      guestId.value = freshGuestId;

      // 2. Resetear la pantalla a un chat totalmente blanco
      activeConversationId.value = null;
      localMessages.value = {};
      conversations.value = [];
      allConvsList.value = [];
      streamingContent.value = '';
      isStreaming.value = false;
      inputMessage.value = '';

      // 3. Reiniciar contadores de cortesía
      guestResponsesCount.value = 0;
      localStorage.setItem('transiai_guest_count', '0');
      showGuestBanner.value = false;
      guestBannerDismissed.value = false;

      loadConversations();
    }

    function goToHome() {
      if (!currentUser.value) {
        // Al volver al inicio siendo invitado, limpiar para que al regresar sea un chat en blanco
        localStorage.removeItem('transiai_guest_id');
        localStorage.removeItem('transiai_guest_count');
        activeConversationId.value = null;
        localMessages.value = {};
        conversations.value = [];
        allConvsList.value = [];
        guestResponsesCount.value = 0;
        showGuestBanner.value = false;
        guestBannerDismissed.value = false;
      }
      router.push('/');
    }

    onMounted(async () => {
      fetchWeather();
      
      // Si entra desde la página de bienvenida (newGuest o promptAuth)
      const fromLanding = route && route.query && (route.query.newGuest === 'true' || route.query.promptAuth === 'true');
      if (fromLanding) {
        activeConversationId.value = null;
        streamingContent.value = '';
        isStreaming.value = false;
        inputMessage.value = '';
      }

      if (!currentUser.value) {
        if (fromLanding) {
          localStorage.removeItem('transiai_guest_id');
          localStorage.removeItem('transiai_guest_count');
          const freshGuestId = 'guest_' + Math.random().toString(36).substring(2, 10);
          localStorage.setItem('transiai_guest_id', freshGuestId);
          guestId.value = freshGuestId;
          guestResponsesCount.value = 0;
          localMessages.value = {};
          conversations.value = [];
          allConvsList.value = [];
          showGuestBanner.value = false;
          guestBannerDismissed.value = false;
          openLoginModal();
        } else {
          await loadConversations();
        }
      } else {
        await loadConversations();
        if (fromLanding) {
          activeConversationId.value = null;
        }
      }
      
      // Mostrar banner si el invitado ya tiene 3 o más respuestas acumuladas
      if (!currentUser.value && guestResponsesCount.value >= 3 && !guestBannerDismissed.value) {
        showGuestBanner.value = true;
      }

      loadModelInfo();

      document.addEventListener('pointerdown', handleGlobalPointerDown, true);
      document.addEventListener('keydown', handleGlobalKeyDown);
    });

    onBeforeUnmount(() => {
      document.removeEventListener('pointerdown', handleGlobalPointerDown, true);
      document.removeEventListener('keydown', handleGlobalKeyDown);
      if (surveyToastTimer) clearTimeout(surveyToastTimer);
    });

    // ─── API FETCHING ────────────────────────────────────────────────────────
    async function loadConversations() {
      try {
        const res = await fetch(`${API_BASE_URL}/api/conversations`, {
          headers: {
            'X-User-Id': currentUserId.value
          }
        });
        if (res.ok) {
          const allConvs = await res.json();
          allConvsList.value = allConvs;
          const hiddenIds = new Set(JSON.parse(localStorage.getItem('transiai_hidden_conv_ids') || '[]'));

          // Retirar clave temporal de borrado para que cualquier consulta nueva siempre sea visible
          if (localStorage.getItem('transiai_activity_cleared_at')) {
            localStorage.removeItem('transiai_activity_cleared_at');
          }

          conversations.value = allConvs.filter(c => !hiddenIds.has(c.id));
        }
      } catch (e) {
        console.error('Error cargando conversaciones:', e);
      }
    }

    async function selectConversation(id) {
      closeMobileDrawers();
      activeConversationId.value = id;
      streamingContent.value = '';

      if (!localMessages.value[id] || localMessages.value[id].length === 0) {
        try {
          const res = await fetch(`${API_BASE_URL}/api/conversations/${id}/messages`);
          if (res.ok) {
            localMessages.value[id] = await res.json();
          }
        } catch (e) {
          console.error('Error cargando mensajes:', e);
          localMessages.value[id] = [];
        }
      }
      await nextTick();
      scrollToBottom();
    }

    const SUPPRESS_DELETE_NOTICE_KEY = 'transiai_suppress_delete_notice_until';
    const dontShowDeleteNoticeAgain = ref(false);

    function isDeleteNoticeSuppressed() {
      const until = localStorage.getItem(SUPPRESS_DELETE_NOTICE_KEY);
      if (!until) return false;
      const num = parseInt(until, 10);
      if (isNaN(num)) return false;
      return Date.now() < num;
    }

    function dismissSuccessClearModal() {
      if (dontShowDeleteNoticeAgain.value) {
        const thirtyDaysMs = 30 * 24 * 60 * 60 * 1000;
        localStorage.setItem(SUPPRESS_DELETE_NOTICE_KEY, String(Date.now() + thirtyDaysMs));
      }
      showSuccessClearModal.value = false;
      dontShowDeleteNoticeAgain.value = false;
    }

    // Eliminación rápida desde la barra lateral: solo quita de Recientes sin popups molestos
    function deleteSidebarConversation(id) {
      if (!id) return;
      const hiddenIds = JSON.parse(localStorage.getItem('transiai_hidden_conv_ids') || '[]');
      if (!hiddenIds.includes(id)) {
        hiddenIds.push(id);
        localStorage.setItem('transiai_hidden_conv_ids', JSON.stringify(hiddenIds));
      }
      conversations.value = conversations.value.filter(c => c.id !== id);
      if (activeConversationId.value === id) {
        activeConversationId.value = null;
      }
    }

    // Eliminación formal desde el panel de Actividad: permanente en base de datos
    function deleteActivityConversation(id) {
      convToDelete.value = id;
      if (isDeleteNoticeSuppressed()) {
        executePermanentDelete(id);
        convToDelete.value = null;
      } else {
        showDeleteModal.value = true;
      }
    }

    async function executePermanentDelete(id) {
      if (!id) return;
      deletingConvId.value = id;
      isDeletingSingle.value = true;
      try {
        await fetch(`${API_BASE_URL}/api/conversations/${id}`, { method: 'DELETE' });
      } catch (e) {
        console.error('Error eliminando conversación en backend:', e);
      } finally {
        allConvsList.value = allConvsList.value.filter(c => c.id !== id);
        conversations.value = conversations.value.filter(c => c.id !== id);
        delete localMessages.value[id];

        const hiddenIds = JSON.parse(localStorage.getItem('transiai_hidden_conv_ids') || '[]');
        if (!hiddenIds.includes(id)) {
          hiddenIds.push(id);
          localStorage.setItem('transiai_hidden_conv_ids', JSON.stringify(hiddenIds));
        }

        if (activeConversationId.value === id) {
          activeConversationId.value = null;
          inputMessage.value = '';
        }
        deletingConvId.value = null;
        isDeletingSingle.value = false;
      }
    }

    async function confirmDelete() {
      const id = convToDelete.value;
      if (!id) return;

      await executePermanentDelete(id);
      showDeleteModal.value = false;
      convToDelete.value = null;

      // Mostrar aviso de éxito en verde TransiAI
      dontShowDeleteNoticeAgain.value = false;
      showSuccessClearModal.value = true;
    }

    async function fetchWeatherForCoords(lat, lon, customName = null) {
      try {
        const res = await fetch(`https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current_weather=true`);
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data = await res.json();
        weatherData.value = data.current_weather;

        if (customName) {
          weatherLocationName.value = customName;
        } else {
          try {
            const geoRes = await fetch(`https://api.bigdatacloud.net/data/reverse-geocode-client?latitude=${lat}&longitude=${lon}&localityLanguage=es`);
            if (geoRes.ok) {
              const geoData = await geoRes.json();
              const place = geoData.city || geoData.locality || geoData.principalSubdivision || geoData.countryName;
              weatherLocationName.value = place ? place : 'Ubicación actual';
            } else {
              weatherLocationName.value = 'Ubicación actual';
            }
          } catch (geoErr) {
            console.warn('Geocodificación inversa fallida:', geoErr);
            weatherLocationName.value = 'Ubicación actual';
          }
        }
      } catch (e) {
        console.error('Error obteniendo clima:', e);
        weatherData.value = null;
      }
    }

    async function fetchWeather() {
      isLocatingWeather.value = true;

      if ('geolocation' in navigator) {
        navigator.geolocation.getCurrentPosition(
          async (position) => {
            try {
              const lat = position.coords.latitude;
              const lon = position.coords.longitude;
              await fetchWeatherForCoords(lat, lon);
            } catch (e) {
              console.error('Error procesando coordenadas GPS:', e);
              await fetchWeatherForCoords(-0.2298, -78.5249, 'Quito (Predeterminado)');
            } finally {
              isLocatingWeather.value = false;
            }
          },
          async (err) => {
            console.warn('Geolocalización rechazada o no disponible. Usando Quito predeterminado:', err.message);
            await fetchWeatherForCoords(-0.2298, -78.5249, 'Quito (Predeterminado)');
            isLocatingWeather.value = false;
          },
          { timeout: 8000, enableHighAccuracy: true }
        );
      } else {
        await fetchWeatherForCoords(-0.2298, -78.5249, 'Quito (Predeterminado)');
        isLocatingWeather.value = false;
      }
    }

    // ─── UI LOGIC ────────────────────────────────────────────────────────────
    function toggleTheme() {
      isDarkMode.value = !isDarkMode.value;
    }

    async function newConversation() {
      closeMobileDrawers();
      const id = crypto.randomUUID();
      activeConversationId.value = id;
      localMessages.value[id] = [];
      inputMessage.value = '';
      streamingContent.value = '';
      isStreaming.value = false;

      isResettingChat.value = true;
      setTimeout(() => {
        isResettingChat.value = false;
      }, 300);

      await nextTick();
      if (inputTextarea.value) {
        inputTextarea.value.focus();
      }
    }


    // ─── ANALYZER LOGIC ──────────────────────────────────────────────────────
    function getInfractionData(content) {
      if (!content) return null;
      const match = content.match(/\[INFRACTION_DATA\]([\s\S]*?)\[\/INFRACTION_DATA\]/i);
      if (match && match[1]) {
        try {
          return JSON.parse(match[1].trim());
        } catch (e) {
          console.error("Error parsing infraction data:", e);
          return null;
        }
      }
      return null;
    }

    function getMessageLegalSources(content) {
      if (!content || typeof content !== 'string') return [];

      // 1. Prioridad Absoluta: Fuentes reales recuperadas por Qdrant enviadas por el backend
      const sourcesMatch = content.match(/\[LEGAL_SOURCES\]([\s\S]*?)\[\/LEGAL_SOURCES\]/i);
      if (sourcesMatch && sourcesMatch[1]) {
        try {
          const parsed = JSON.parse(sourcesMatch[1].trim());
          if (Array.isArray(parsed) && parsed.length > 0) {
            return parsed;
          }
        } catch (e) {
          console.warn("Error parsing real legal sources:", e);
        }
      }

      // Si el backend no envió [LEGAL_SOURCES] y el texto no cita artículos legales ni tiene bloque de infracciones,
      // no emite pastillas de respaldo pasivo (saludos, cortesías o rechazos fuera de dominio)
      if (!/(?:arts?\.?|art[ií]culos?)\s*\d+/i.test(content) && !content.includes('[INFRACTION_DATA]')) {
        return [];
      }

      // 2. Respaldo pasivo por mención explícita del cuerpo legal (cero rangos numéricos inventados)
      const cleanText = content
        .replace(/\[INFRACTION_DATA\][\s\S]*?\[\/INFRACTION_DATA\]/gi, '')
        .replace(/\[LEGAL_SOURCES\][\s\S]*?\[\/LEGAL_SOURCES\]/gi, '');
      const lower = cleanText.toLowerCase();

      const sourcesFound = [];
      const seenKeys = new Set();

      if (lower.includes('código del trabajo') || lower.includes('codigo del trabajo') || lower.includes('laboral')) {
        if (!seenKeys.has('trabajo')) {
          seenKeys.add('trabajo');
          sourcesFound.push({
            id: 'trabajo',
            badge: 'Código del Trabajo',
            title: 'Código del Trabajo del Ecuador',
            article: 'Código del Trabajo',
            extract: 'Disposiciones normativas sobre responsabilidades laborales, avisos al Inspector del Trabajo e indemnizaciones.'
          });
        }
      }

      if (lower.includes('reglamento') || lower.includes('lotttsv') || lower.includes('tránsito y seguridad vial')) {
        const isReglamento = lower.includes('reglamento');
        const key = isReglamento ? 'reglamento' : 'lotttsv';
        if (!seenKeys.has(key)) {
          seenKeys.add(key);
          sourcesFound.push({
            id: key,
            badge: isReglamento ? 'Reglamento LOTTTSV' : 'LOTTTSV',
            title: isReglamento ? 'Reglamento General para la Aplicación de la LOTTTSV' : 'Ley Orgánica de Transporte Terrestre, Tránsito y Seguridad Vial',
            article: isReglamento ? 'Reglamento LOTTTSV' : 'LOTTTSV',
            extract: 'Normativa oficial ecuatoriana que rige el transporte terrestre, tránsito y procedimientos de seguridad vial.'
          });
        }
      }

      if (lower.includes('coip') || lower.includes('código orgánico integral penal') || lower.includes('penal')) {
        if (!seenKeys.has('coip')) {
          seenKeys.add('coip');
          sourcesFound.push({
            id: 'coip',
            badge: 'COIP Tránsito',
            title: 'Código Orgánico Integral Penal (COIP)',
            article: 'COIP Tránsito',
            extract: 'Tipifica las contravenciones y delitos de tránsito, sanciones, multas y penas aplicables en Ecuador.'
          });
        }
      }

      if (lower.includes('constitución') || lower.includes('constitucion')) {
        if (!seenKeys.has('constitucion')) {
          seenKeys.add('constitucion');
          sourcesFound.push({
            id: 'constitucion',
            badge: 'Constitución',
            title: 'Constitución de la República del Ecuador',
            article: 'Constitución',
            extract: 'Norma suprema que ampara los derechos constitucionales, el debido proceso y la libre movilidad.'
          });
        }
      }

      return sourcesFound;
    }


    function getAnalyzedCount(content) {
      if (!content || typeof content !== 'string') return 0;
      if (!/(?:arts?\.?|art[ií]culos?)\s*\d+/i.test(content) && !content.includes('[INFRACTION_DATA]') && !content.includes('[LEGAL_SOURCES]')) {
        return 0;
      }
      const cleanText = content
        .replace(/\[INFRACTION_DATA\][\s\S]*?\[\/INFRACTION_DATA\]/gi, '')
        .replace(/\[LEGAL_SOURCES\][\s\S]*?\[\/LEGAL_SOURCES\]/gi, '');

      const articleRegex = /(?:Arts?\.?|Art[ií]culos?)\s*(\d+(?:\s*(?:y|,|al|-)\s*\d+)*)/gi;
      let match;
      const uniqueNumbers = new Set();
      while ((match = articleRegex.exec(cleanText)) !== null) {
        const nums = match[1].split(/[\s,y\-\/al]+/).map(n => parseInt(n.trim(), 10)).filter(n => !isNaN(n));
        nums.forEach(n => uniqueNumbers.add(n));
      }

      if (uniqueNumbers.size > 0) {
        return uniqueNumbers.size;
      }

      const qdrantSources = getMessageLegalSources(content);
      return qdrantSources ? qdrantSources.length : 0;
    }

    function getGravityClass(gravity) {
      if (!gravity) return 'color-green';
      const g = gravity.toUpperCase();
      if (g === 'MUY GRAVE') return 'color-red';
      if (g === 'GRAVE') return 'color-orange';
      return 'color-green';
    }

    function getNeedleAngle(gravity) {
      if (!gravity) return 'rotate(-60deg)';
      const g = gravity.toUpperCase();
      if (g === 'LEVE') return 'rotate(-60deg)';
      if (g === 'GRAVE') return 'rotate(0deg)';
      return 'rotate(60deg)'; // MUY GRAVE
    }

    function formatActivityTime(dateStr) {
      if (!dateStr) return 'Reciente';
      try {
        let d;
        if (dateStr.includes('+') || dateStr.endsWith('Z') || dateStr.includes('-05:00')) {
          d = new Date(dateStr);
        } else {
          d = new Date(dateStr + 'Z');
        }
        if (isNaN(d.getTime())) return dateStr.substring(11, 16);
        return d.toLocaleTimeString('es-EC', {
          timeZone: 'America/Guayaquil',
          hour: '2-digit',
          minute: '2-digit',
          hour12: false
        });
      } catch (e) {
        return dateStr.substring(11, 16);
      }
    }

    // ─── CHAT LOGIC ──────────────────────────────────────────────────────────
    function scrollToLatestPrompt() {
      if (!chatArea.value) return;
      const userMessages = chatArea.value.querySelectorAll('.message.user');
      const targetMsg = userMessages[userMessages.length - 1];
      if (targetMsg) {
        targetMsg.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    async function executeChatStream(text, convId, fileToAttach) {
      isStreaming.value = true;
      streamingContent.value = '';

      await nextTick();
      scrollToLatestPrompt();

      try {
        const response = await fetch(`${API_BASE_URL}/api/chat`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'X-User-Id': currentUserId.value
          },
          body: JSON.stringify({
            message: text,
            conversationId: convId,
            model: selectedModel.value,
            userId: currentUserId.value,
            attachedFileName: fileToAttach ? fileToAttach.name : null
          })
        });

        if (!response.ok) throw new Error(`HTTP ${response.status}`);

        const reader = response.body.getReader();
        const decoder = new TextDecoder();
        let buffer = '';
        let currentEvent = '';
        let sseErrorReceived = false;
        let sseErrorMessage = '';

        // Micro-despachador ultra rápido (4-5ms) para escritura viva fluida sin frenar la velocidad
        const tokenQueue = [];
        let isTyping = false;

        async function drainQueue() {
          if (isTyping) return;
          isTyping = true;
          while (tokenQueue.length > 0) {
            const step = tokenQueue.length > 80 ? 8 : (tokenQueue.length > 30 ? 4 : (tokenQueue.length > 10 ? 2 : 1));
            const chars = tokenQueue.splice(0, step).join('');
            streamingContent.value += chars;
            await nextTick();
            const delay = tokenQueue.length > 40 ? 1 : 5;
            await new Promise(r => setTimeout(r, delay));
          }
          isTyping = false;
        }

        function pushTokens(chunkText) {
          for (let i = 0; i < chunkText.length; i++) {
            tokenQueue.push(chunkText[i]);
          }
          drainQueue();
        }

        while (true) {
          const { done, value } = await reader.read();
          if (done) break;

          buffer += decoder.decode(value, { stream: true });
          const lines = buffer.split('\n');
          buffer = lines.pop() || '';

          for (const line of lines) {
            const trimmed = line.trim();
            if (!trimmed) continue;

            if (trimmed.startsWith('event:')) {
              currentEvent = trimmed.slice(6).trim();
            } else if (trimmed.startsWith('data:')) {
              const data = trimmed.slice(5).trim();
              if (currentEvent === 'token') {
                try {
                  const binaryString = atob(data);
                  const bytes = new Uint8Array(binaryString.length);
                  for (let i = 0; i < binaryString.length; i++) bytes[i] = binaryString.charCodeAt(i);
                  const decodedChunk = new TextDecoder('utf-8').decode(bytes);
                  pushTokens(decodedChunk);
                } catch (e) {}
              } else if (currentEvent === 'model') {
                if (data) {
                  selectedModel.value = data;
                  isFallbackActive.value = Boolean(configuredModel.value && data.toLowerCase() !== configuredModel.value.toLowerCase());
                }
              } else if (currentEvent === 'error') {
                console.error('SSE Error recibido:', data);
                sseErrorReceived = true;
                sseErrorMessage = formatSseErrorMessage(data);
              }
            }
          }
        }

        // Aguardar breves milisegundos si la cola está vaciándose
        while (tokenQueue.length > 0 || isTyping) {
          await new Promise(r => setTimeout(r, 10));
        }

        if (sseErrorReceived) {
          const combinedContent = streamingContent.value
            ? `${streamingContent.value}\n\n${sseErrorMessage}`
            : sseErrorMessage;
          localMessages.value[convId].push({
            role: 'assistant',
            content: combinedContent,
            isError: true,
            retryPrompt: text
          });
        } else if (streamingContent.value) {
          localMessages.value[convId].push({
            role: 'assistant',
            content: streamingContent.value
          });

          // Conteo de respuestas para modo invitado
          if (!currentUser.value) {
            guestResponsesCount.value++;
            localStorage.setItem('transiai_guest_count', String(guestResponsesCount.value));
            if (guestResponsesCount.value >= 3 && !guestBannerDismissed.value) {
              showGuestBanner.value = true;
            }
          }

          // Franja temporal y pop-up flotante de encuesta
          surveyCompletedResponses.value++;
          if (SHOW_SURVEY_BANNER && surveyCompletedResponses.value === 1 && !surveyToastShownOnce.value && !surveyClicked.value) {
            surveyToastShownOnce.value = true;
            if (surveyToastTimer) clearTimeout(surveyToastTimer);
            surveyToastTimer = setTimeout(() => {
              if (!surveyClicked.value) {
                showSurveyToast.value = true;
              }
            }, 3000);
          }
          if (SHOW_SURVEY_BANNER && surveyCompletedResponses.value === 2 && surveyBannerDismissed.value && !surveyReappearedOnce.value && !surveyClicked.value) {
            surveyBannerDismissed.value = false;
            surveyReappearedOnce.value = true;
          }
        } else {
          localMessages.value[convId].push({
            role: 'assistant',
            content: '⚠️ No se pudo obtener una respuesta completa en este momento por una intermitencia de conexión. Puedes volver a intentarlo.',
            isError: true,
            retryPrompt: text
          });
        }
      } catch (e) {
        console.error(e);
        const errMsg = (e && e.message && e.message.startsWith('HTTP '))
          ? formatSseErrorMessage(e.message)
          : '❌ **Error de conexión temporal con el servidor:** Verifica tu conexión a internet o intenta nuevamente.';
        localMessages.value[convId].push({
          role: 'assistant',
          content: errMsg,
          isError: true,
          retryPrompt: text
        });
      } finally {
        streamingContent.value = '';
        isStreaming.value = false;
        await loadConversations(); // Reload history after replying
        await nextTick();
        scrollToLatestPrompt();
      }
    }

    async function retryMessage(promptText) {
      if (!promptText || isStreaming.value) return;
      const convId = activeConversationId.value;
      if (!convId || !localMessages.value[convId]) return;

      // Retirar el mensaje de error anterior para reintentar limpiamente
      if (localMessages.value[convId].length > 0 && localMessages.value[convId][localMessages.value[convId].length - 1].role === 'assistant') {
        localMessages.value[convId].pop();
      }

      await executeChatStream(promptText, convId, null);
    }

    async function sendMessage() {
      const text = inputMessage.value.trim();
      if (!text || isStreaming.value || isUploading.value) return;

      if (!activeConversationId.value) newConversation();
      const convId = activeConversationId.value;

      if (!localMessages.value[convId]) localMessages.value[convId] = [];

      const fileToAttach = attachedFile.value && attachedFile.value.status === 'success' ? { ...attachedFile.value } : null;

      localMessages.value[convId].push({
        role: 'user',
        content: text,
        attachedFile: fileToAttach ? { name: fileToAttach.name } : null
      });

      if (fileToAttach) {
        attachedFile.value = null;
      }

      inputMessage.value = '';
      if (inputTextarea.value) {
        inputTextarea.value.style.height = 'auto';
      }

      await executeChatStream(text, convId, fileToAttach);
    }

    function sendSuggestion(text) {
      inputMessage.value = text;
      sendMessage();
    }

    function scrollToBottom() {
      if (chatArea.value) chatArea.value.scrollTop = chatArea.value.scrollHeight;
    }

    const copiedMessageIdx = ref(null);

    async function copyMessageText(content, idx) {
      if (!content) return;
      const clean = content
        .replace(/\[INFRACTION_DATA\][\s\S]*?(?:\[\/INFRACTION_DATA\]|$)/gi, '')
        .replace(/\[LEGAL_SOURCES\][\s\S]*?(?:\[\/LEGAL_SOURCES\]|$)/gi, '')
        .trim();
      let copied = false;
      if (typeof navigator !== 'undefined' && navigator.clipboard && navigator.clipboard.writeText) {
        try {
          await navigator.clipboard.writeText(clean);
          copied = true;
        } catch (e) {
          // Fallback a execCommand
        }
      }
      if (!copied && typeof document !== 'undefined') {
        try {
          const ta = document.createElement('textarea');
          ta.value = clean;
          ta.style.position = 'fixed';
          ta.style.opacity = '0';
          ta.style.left = '-9999px';
          document.body.appendChild(ta);
          ta.focus();
          ta.select();
          document.execCommand('copy');
          document.body.removeChild(ta);
          copied = true;
        } catch (err) {
          console.warn('Fallback copy error:', err);
        }
      }

      copiedMessageIdx.value = idx;
      setTimeout(() => {
        if (copiedMessageIdx.value === idx) {
          copiedMessageIdx.value = null;
        }
      }, 2000);
    }

    // ─── EDICIÓN IN-PLACE (ESTILO GEMINI) ────────────────────────────────────
    const editingMessageIdx = ref(null);
    const editingMessageText = ref('');
    const inplaceTextareaRef = ref(null);

    function startEditingUserMessage(msg, idx) {
      closeRightPanel();
      closeMobileDrawers();
      editingMessageIdx.value = idx;
      editingMessageText.value = msg.content;
      nextTick(() => {
        if (inplaceTextareaRef.value) {
          inplaceTextareaRef.value.focus();
          try {
            const len = editingMessageText.value.length;
            inplaceTextareaRef.value.setSelectionRange(len, len);
          } catch (e) {}
          adjustInplaceTextareaHeight();
        }
      });
    }

    function cancelEditingUserMessage() {
      editingMessageIdx.value = null;
      editingMessageText.value = '';
    }

    function adjustInplaceTextareaHeight() {
      if (!inplaceTextareaRef.value) return;
      inplaceTextareaRef.value.style.height = 'auto';
      inplaceTextareaRef.value.style.height = `${Math.min(inplaceTextareaRef.value.scrollHeight, 240)}px`;
    }

    async function submitUpdatedMessage(idx) {
      const newText = editingMessageText.value.trim();
      if (!newText || isStreaming.value) return;

      const convId = activeConversationId.value;
      if (!convId || !localMessages.value[convId]) return;

      // Actualizar el contenido del mensaje
      localMessages.value[convId][idx].content = newText;

      // Truncar la conversación a partir de este mensaje para regenerar respuesta fresca
      localMessages.value[convId] = localMessages.value[convId].slice(0, idx + 1);

      cancelEditingUserMessage();

      // Disparar la respuesta con el prompt actualizado
      await executeChatStream(newText, convId, null);
    }

    function editUserMessage(text) {
      if (!text) return;
      inputMessage.value = text;
      nextTick(() => {
        if (inputTextarea.value) {
          inputTextarea.value.focus();
          try {
            const len = inputMessage.value.length;
            inputTextarea.value.setSelectionRange(len, len);
          } catch (e) {}
          adjustTextareaHeight();
          inputTextarea.value.scrollIntoView({ behavior: 'smooth', block: 'end' });
        }
      });
    }

    function formatMessage(content, role = 'assistant', isLiveStreaming = false) {
      if (!content) return '';

      // Si el mensaje es del usuario, renderizarlo limpio sin pastillas ni citas legales
      if (role === 'user') {
        let clean = content.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
        return clean.replace(/\n/g, '<br>');
      }

      const qdrantSources = getMessageLegalSources(content);
      // Ocultar los bloques de metadatos del sistema y normalizar fórmulas
      let text = content
        .replace(/\[INFRACTION_DATA\][\s\S]*?(?:\[\/INFRACTION_DATA\]|$)/gi, '')
        .replace(/\[LEGAL_SOURCES\][\s\S]*?(?:\[\/LEGAL_SOURCES\]|$)/gi, '')
        .replace(/\\times/g, '×')
        .replace(/\\text\{([^}]*)\}/g, '$1')
        .replace(/\\\$/g, '$')
        .trim();

      const paragraphs = text.split(/\n\n+/);

      // Separar párrafos analíticos del descargo legal obligatorio
      const analyticalIndices = [];
      for (let i = 0; i < paragraphs.length; i++) {
        const pTrim = (paragraphs[i] || '').trim();
        if (pTrim && !pTrim.startsWith('⚠️') && !pTrim.includes('Nota: Esta información es generada')) {
          analyticalIndices.push(i);
        }
      }

      // Helper para renderizar la pastilla HTML con tooltip
      function buildPillHtml(src) {
        const safeExtract = (src.extract || '').replace(/"/g, '&quot;');
        return ` <span class="gemini-inline-cite-wrapper">` +
               `<span class="gemini-inline-cite">${src.badge}</span>` +
               `<span class="gemini-tooltip-popover">` +
               `<span class="tooltip-header"><span class="tooltip-title">${src.title}</span></span>` +
               `<span class="tooltip-article-badge">${src.article || 'Normativa oficial'}</span>` +
               `<span class="tooltip-extract">&quot;${safeExtract}&quot;</span>` +
               `</span></span>`;
      }

      // Mapa de pastillas por índice de párrafo (cada ley solo aparece una vez)
      const pillsByParagraph = new Map();

      if (qdrantSources && qdrantSources.length > 0) {
        // Deduplicar fuentes reales por badge único
        const uniqueSources = [];
        const seenBadges = new Set();
        for (const s of qdrantSources) {
          if (s.badge && !seenBadges.has(s.badge)) {
            seenBadges.add(s.badge);
            uniqueSources.push(s);
          }
        }

        if (uniqueSources.length === 1) {
          // Una sola ley consultada: Colocar su pastilla al final del último párrafo analítico
          if (analyticalIndices.length > 0) {
            const lastIdx = analyticalIndices[analyticalIndices.length - 1];
            pillsByParagraph.set(lastIdx, [buildPillHtml(uniqueSources[0])]);
          }
        } else {
          // Múltiples leyes consultadas: Asignar a párrafos afines o agrupar al final
          const unassignedSources = [];

          for (const src of uniqueSources) {
            const bLower = (src.badge || '').toLowerCase();
            let matchedIdx = -1;

            // Buscar el último párrafo que mencione específicamente esta ley o su artículo
            for (let i = analyticalIndices.length - 1; i >= 0; i--) {
              const pIdx = analyticalIndices[i];
              const pText = (paragraphs[pIdx] || '').toLowerCase();

              const hasArticle = src.article && src.article.startsWith('Art.') && pText.includes(src.article.toLowerCase());
              let hasLawMention = false;

              if (bLower.includes('trabajo')) {
                hasLawMention = pText.includes('código del trabajo') || pText.includes('codigo del trabajo') || pText.includes('código de trabajo') || pText.includes('codigo de trabajo') || pText.includes('laboral') || pText.includes('iess');
              } else if (bLower.includes('coip')) {
                hasLawMention = pText.includes('coip') || pText.includes('penal') || pText.includes('fiscal') || pText.includes('aprehender');
              } else if (bLower.includes('cogep')) {
                hasLawMention = pText.includes('cogep') || pText.includes('general de procesos');
              } else if (bLower.includes('constituc')) {
                hasLawMention = pText.includes('constitución') || pText.includes('constitucion');
              } else if (bLower.includes('reglamento')) {
                hasLawMention = pText.includes('reglamento general') || pText.includes('reglamento lotttsv') || (pText.includes('reglamento') && (pText.includes('tránsito') || pText.includes('transito') || pText.includes('vehículo')));
              } else if (bLower.includes('lotttsv')) {
                hasLawMention = pText.includes('lotttsv') || pText.includes('ley de transporte') || pText.includes('ley orgánica de transporte');
              }

              if (hasArticle || hasLawMention) {
                matchedIdx = pIdx;
                break;
              }
            }

            if (matchedIdx !== -1) {
              const current = pillsByParagraph.get(matchedIdx) || [];
              current.push(buildPillHtml(src));
              pillsByParagraph.set(matchedIdx, current);
            } else {
              unassignedSources.push(src);
            }
          }

          // Fuentes no asignadas a un párrafo específico se colocan al final del bloque analítico
          if (unassignedSources.length > 0 && analyticalIndices.length > 0) {
            const lastIdx = analyticalIndices[analyticalIndices.length - 1];
            const current = pillsByParagraph.get(lastIdx) || [];
            unassignedSources.forEach(s => current.push(buildPillHtml(s)));
            pillsByParagraph.set(lastIdx, current);
          }
        }
      }

      // Renderizar texto formateando párrafos con sus pastillas únicas
      const formattedParagraphs = paragraphs.map((p, idx) => {
        let trimmed = p.trim();
        if (!trimmed) return '';

        let h = trimmed.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;');
        h = h.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
        h = h.replace(/\n/g, '<br>');

        const pills = isLiveStreaming ? null : pillsByParagraph.get(idx);
        if (pills && pills.length > 0) {
          h += pills.join('');
        }
        return h;
      });

      return formattedParagraphs.join('<br><br>');
    }

    // File Upload State (Estilo Gemini con diseño TransiAI)
    const fileInputRef = ref(null);
    const isUploading = ref(false);
    const attachedFile = ref(null);
    let uploadAbortController = null;

    function removeAttachedFile() {
      if (uploadAbortController) {
        try { uploadAbortController.abort(); } catch (e) {}
        uploadAbortController = null;
      }
      isUploading.value = false;
      attachedFile.value = null;
      if (fileInputRef.value) fileInputRef.value.value = '';
    }

    async function handleFileUpload(event) {
      const file = event.target.files && event.target.files[0];
      if (!file) return;

      if (uploadAbortController) {
        try { uploadAbortController.abort(); } catch (e) {}
      }
      uploadAbortController = new AbortController();

      isUploading.value = true;
      attachedFile.value = {
        name: file.name,
        status: 'uploading',
        message: 'Adjuntando documento...'
      };

      const formData = new FormData();
      formData.append('file', file);

      try {
        const response = await fetch(`${API_BASE_URL}/api/documents/upload`, {
          method: 'POST',
          body: formData,
          signal: uploadAbortController.signal
        });

        const data = await response.json();

        if (response.ok && data.status === 'success') {
          attachedFile.value = {
            name: file.name,
            status: 'success',
            message: 'Documento listo para consultar'
          };
        } else {
          attachedFile.value = {
            name: file.name,
            status: 'error',
            message: data.message || 'No se pudo procesar el documento'
          };
        }
      } catch (e) {
        if (e.name === 'AbortError') {
          return;
        }
        console.error('Error al subir documento:', e);
        attachedFile.value = {
          name: file.name,
          status: 'error',
          message: 'Error de conexión con el servidor'
        };
      } finally {
        isUploading.value = false;
        uploadAbortController = null;
        if (fileInputRef.value) fileInputRef.value.value = '';
      }
    }

    function adjustTextareaHeight() {
      if (!inputTextarea.value) return;
      inputTextarea.value.style.height = 'auto';
      const newHeight = Math.min(inputTextarea.value.scrollHeight, 180);
      inputTextarea.value.style.height = `${newHeight}px`;
    }

    function openActivityModal() {
      showSettingsMenu.value = false;
      showActivityModal.value = true;
    }

    function openModelModal() {
      showSettingsMenu.value = false;
      showThemeSubmenu.value = false;
      showModelModal.value = true;
      loadModelInfo();
    }

    function openLegalModal() {
      showSettingsMenu.value = false;
      showLegalModal.value = true;
    }

    const hoveredConvTitle = ref('');
    const hoveredTooltipTop = ref(0);

    function onConvMouseEnter(event, title) {
      if (typeof window !== 'undefined' && window.innerWidth <= 1024) return;
      if (!event || !event.currentTarget) return;
      const rect = event.currentTarget.getBoundingClientRect();
      const sidebarEl = event.currentTarget.closest('.sidebar');
      if (sidebarEl) {
        const sidebarRect = sidebarEl.getBoundingClientRect();
        hoveredTooltipTop.value = (rect.top - sidebarRect.top) + (rect.height / 2);
      } else {
        hoveredTooltipTop.value = rect.top + (rect.height / 2);
      }
      hoveredConvTitle.value = title || 'Consulta de tránsito';
    }

    function onConvMouseLeave() {
      hoveredConvTitle.value = '';
    }

    async function confirmClearAllHistory() {
      if (isClearingHistory.value) return;
      isClearingHistory.value = true;
      let currentIds = conversations.value.map(c => c.id);
      try {
        // Efecto visual inmediato: limpiar la lista reactiva en pantalla al instante
        allConvsList.value = [];
        conversations.value = [];
        localMessages.value = {};
        activeConversationId.value = null;

        const res = await fetch(`${API_BASE_URL}/api/conversations`, {
          headers: { 'X-User-Id': currentUserId.value }
        }).catch(() => null);
        if (res && res.ok) {
          const remoteConvs = await res.json().catch(() => []);
          currentIds = Array.from(new Set([...currentIds, ...remoteConvs.map(c => c.id)]));
        }

        // 1. Eliminar en PostgreSQL usando el endpoint DELETE /api/conversations con filtro de usuario
        await fetch(`${API_BASE_URL}/api/conversations`, {
          method: 'DELETE',
          headers: { 'X-User-Id': currentUserId.value }
        }).catch(err => {
          console.warn('DELETE /api/conversations:', err);
        });

        // 2. Si hay IDs activos, asegurar borrado individual como garantía adicional
        if (currentIds.length > 0) {
          await Promise.allSettled(currentIds.map(id => fetch(`${API_BASE_URL}/api/conversations/${id}`, { method: 'DELETE' })));
        }
      } catch (e) {
        console.error('Error al borrar todo el historial en backend:', e);
      } finally {
        // 3. Persistir IDs en localStorage y retirar filtro temporal para permitir nuevos chats
        const previouslyHidden = JSON.parse(localStorage.getItem('transiai_hidden_conv_ids') || '[]');
        const allHidden = Array.from(new Set([...previouslyHidden, ...currentIds]));
        localStorage.setItem('transiai_hidden_conv_ids', JSON.stringify(allHidden));
        localStorage.removeItem('transiai_activity_cleared_at');

        // 4. Limpiar estado reactivo definitivo
        allConvsList.value = [];
        conversations.value = [];
        localMessages.value = {};
        activeConversationId.value = null;
        isClearingHistory.value = false;

        // 5. Cerrar modales y notificar éxito
        showConfirmClearAllModal.value = false;
        showActivityModal.value = false;
        dontShowDeleteNoticeAgain.value = false;
        showSuccessClearModal.value = true;
      }
    }

    function clearChatActivity() {
      showConfirmClearAllModal.value = true;
    }

    return {
      currentUser, showGuestBanner, showLoginModal, showUserMenu, openLoginModal, dismissGuestBanner, logoutUser, goToHome,
      conversations, allConvsList, activeConversationId, currentMessages, inputMessage, isStreaming, streamingContent,
      chatArea, selectedModel, configuredModel, fallbackModels, isFallbackActive, formatModelDisplayName, settingsAnchorRef, settingsMenuRef, settingsMenuStyle, toggleSettingsMenu, isCloudEnvironment, weatherData, trafficAlerts, suggestedQuestions, isDarkMode,
      showDeleteModal, showConfirmClearAllModal, isClearingHistory, convToDelete, weatherLocationName, isLocatingWeather,
      weatherCondition, fetchWeather, isSidebarCollapsed, isRightPanelOpen, rightPanelTab,
      isDeletingSingle, deletingConvId, toggleSidebar, toggleRightPanel, closeRightPanel, onSuggestionClick,
      inputTextarea, isResettingChat,
      fileInputRef, isUploading, attachedFile, removeAttachedFile, handleFileUpload, adjustTextareaHeight,
      showSettingsMenu, showThemeSubmenu, showActivityModal, showModelModal, showLegalModal, showSuccessClearModal,
      dontShowDeleteNoticeAgain, dismissSuccessClearModal,
      openActivityModal, openModelModal, openLegalModal, clearChatActivity, confirmClearAllHistory, formatActivityTime,
      isMobileSidebarOpen, isMobileWidgetsOpen, closeMobileDrawers,
      hoveredConvTitle, hoveredTooltipTop, onConvMouseEnter, onConvMouseLeave,
      newConversation, selectConversation, deleteSidebarConversation, deleteActivityConversation, confirmDelete, sendMessage, sendSuggestion, 
      getInfractionData, getGravityClass, getNeedleAngle, formatMessage, getMessageLegalSources, getAnalyzedCount, toggleTheme,
      copiedMessageIdx, copyMessageText, editUserMessage,
      editingMessageIdx, editingMessageText, inplaceTextareaRef, startEditingUserMessage, cancelEditingUserMessage, adjustInplaceTextareaHeight, submitUpdatedMessage,
      retryMessage,
      SHOW_SURVEY_BANNER, SURVEY_URL, surveyBannerDismissed, showSurveyToast, onSurveyLinkClick, dismissSurveyToast,
      handleChatAreaHover, handleChatAreaClick,
      carrosLogo, clipIcon, robotLogo
    };
  }
};

</script>
