<template>
  <div class="settings-sidebar">
    <!-- Cabeçalho do Dashboard -->
    <div class="dashboard-header">
      <h2>Dashboard de Agendamento</h2>
      <p>Controle sua presença nos eventos</p>
    </div>

    <!-- Filtros e Busca -->
    <div class="dashboard-filters">
      <div class="filter-group">
        <label for="date-filter">Filtrar por data:</label>
        <input 
          type="date" 
          id="date-filter" 
          v-model="dateFilter"
          class="filter-input"
        >
      </div>
      <div class="filter-group">
        <label for="status-filter">Status:</label>
        <select 
          id="status-filter" 
          v-model="statusFilter"
          class="filter-input"
        >
          <option value="all">Todos</option>
          <option value="confirmed">Confirmados</option>
          <option value="pending">Pendentes</option>
          <option value="cancelled">Cancelados</option>
        </select>
      </div>
    </div>

    <!-- Estatísticas Rápidas -->
    <div class="stats-cards">
      <div class="stat-card">
        <div class="stat-number">{{ confirmedCount }}</div>
        <div class="stat-label">Confirmados</div>
      </div>
      <div class="stat-card">
        <div class="stat-number">{{ pendingCount }}</div>
        <div class="stat-label">Pendentes</div>
      </div>
      <div class="stat-card">
        <div class="stat-number">{{ totalEvents }}</div>
        <div class="stat-label">Total</div>
      </div>
    </div>

    <!-- Lista de Agendamentos -->
    <div class="scheduling-list">
      <h3>Próximos Agendamentos</h3>
      
      <div 
        v-for="event in filteredEvents" 
        :key="event.id"
        class="event-card"
        :class="{
          'confirmed': event.status === 'confirmed',
          'pending': event.status === 'pending',
          'cancelled': event.status === 'cancelled'
        }"
      >
        <div class="event-info">
          <h4 class="event-title">{{ event.title }}</h4>
          <p class="event-date">
            <i class="icon-calendar"></i>
            {{ formatDate(event.date) }} às {{ event.time }}
          </p>
          <p class="event-location">
            <i class="icon-location"></i>
            {{ event.location }}
          </p>
        </div>
        
        <div class="event-actions">
          <div class="status-badge" :class="event.status">
            {{ getStatusText(event.status) }}
          </div>
          
          <div class="action-buttons">
            <button 
              v-if="event.status !== 'confirmed'"
              @click="confirmPresence(event.id)"
              class="btn-confirm"
              :disabled="isPastEvent(event.date)"
            >
              <i class="icon-check"></i>
              Confirmar
            </button>
            
            <button 
              v-if="event.status === 'confirmed'"
              @click="cancelPresence(event.id)"
              class="btn-cancel"
              :disabled="isPastEvent(event.date)"
            >
              <i class="icon-close"></i>
              Cancelar
            </button>
          </div>
        </div>
      </div>

      <!-- Mensagem quando não há eventos -->
      <div v-if="filteredEvents.length === 0" class="no-events">
        <p>Nenhum agendamento encontrado</p>
      </div>
    </div>

    <!-- Modal de Confirmação -->
    <div v-if="showConfirmationModal" class="modal-overlay">
      <div class="modal">
        <h3>Confirmar Presença</h3>
        <p>Tem certeza que deseja confirmar sua presença em "{{ selectedEvent?.title }}"?</p>
        <div class="modal-actions">
          <button @click="confirmModal" class="btn-primary">Sim, Confirmar</button>
          <button @click="closeModal" class="btn-secondary">Cancelar</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SettingsSidebar',
  data() {
    return {
      dateFilter: '',
      statusFilter: 'all',
      showConfirmationModal: false,
      selectedEvent: null,
      events: [
        {
          id: 1,
          title: 'Reunião de Equipe',
          date: '2024-01-15',
          time: '14:00',
          location: 'Sala de Reuniões A',
          status: 'pending'
        },
        {
          id: 2,
          title: 'Apresentação do Projeto',
          date: '2024-01-16',
          time: '10:00',
          location: 'Auditório Principal',
          status: 'confirmed'
        },
        {
          id: 3,
          title: 'Treinamento Técnico',
          date: '2024-01-17',
          time: '09:00',
          location: 'Sala de Treinamento',
          status: 'pending'
        },
        {
          id: 4,
          title: 'Revisão Mensal',
          date: '2024-01-18',
          time: '16:00',
          location: 'Sala de Reuniões B',
          status: 'cancelled'
        }
      ]
    }
  },
  computed: {
    filteredEvents() {
      let filtered = this.events;

      // Filtrar por data
      if (this.dateFilter) {
        filtered = filtered.filter(event => event.date === this.dateFilter);
      }

      // Filtrar por status
      if (this.statusFilter !== 'all') {
        filtered = filtered.filter(event => event.status === this.statusFilter);
      }

      // Ordenar por data
      return filtered.sort((a, b) => new Date(a.date) - new Date(b.date));
    },
    confirmedCount() {
      return this.events.filter(event => event.status === 'confirmed').length;
    },
    pendingCount() {
      return this.events.filter(event => event.status === 'pending').length;
    },
    totalEvents() {
      return this.events.length;
    }
  },
  methods: {
    formatDate(dateString) {
      const options = { day: '2-digit', month: '2-digit', year: 'numeric' };
      return new Date(dateString).toLocaleDateString('pt-BR', options);
    },
    getStatusText(status) {
      const statusMap = {
        'confirmed': 'Confirmado',
        'pending': 'Pendente',
        'cancelled': 'Cancelado'
      };
      return statusMap[status] || status;
    },
    confirmPresence(eventId) {
      this.selectedEvent = this.events.find(event => event.id === eventId);
      this.showConfirmationModal = true;
    },
    cancelPresence(eventId) {
      const event = this.events.find(event => event.id === eventId);
      if (event && confirm(`Deseja cancelar sua presença em "${event.title}"?`)) {
        event.status = 'cancelled';
        this.showToast('Presença cancelada com sucesso!');
      }
    },
    confirmModal() {
      if (this.selectedEvent) {
        this.selectedEvent.status = 'confirmed';
        this.showToast('Presença confirmada com sucesso!');
      }
      this.closeModal();
    },
    closeModal() {
      this.showConfirmationModal = false;
      this.selectedEvent = null;
    },
    isPastEvent(dateString) {
      return new Date(dateString) < new Date();
    },
    showToast(message) {
      // Implementação simples de toast - você pode substituir por uma biblioteca
      const toast = document.createElement('div');
      toast.className = 'toast-message';
      toast.textContent = message;
      toast.style.cssText = `
        position: fixed;
        top: 20px;
        right: 20px;
        background: #4CAF50;
        color: white;
        padding: 12px 20px;
        border-radius: 4px;
        z-index: 1000;
        animation: slideIn 0.3s ease;
      `;
      
      document.body.appendChild(toast);
      
      setTimeout(() => {
        toast.remove();
      }, 3000);
    }
  },
  mounted() {
    // Aqui você pode carregar os dados reais da API
    console.log('Dashboard de agendamento carregado');
  }
}
</script>

<style scoped>
.settings-sidebar {
  padding: 20px;
  background: #f8f9fa;
  min-height: 100vh;
}

.dashboard-header {
  text-align: center;
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 1px solid #e0e0e0;
}

.dashboard-header h2 {
  color: #2c3e50;
  margin-bottom: 8px;
}

.dashboard-header p {
  color: #7f8c8d;
  margin: 0;
}

.dashboard-filters {
  display: flex;
  gap: 15px;
  margin-bottom: 25px;
  flex-wrap: wrap;
}

.filter-group {
  display: flex;
  flex-direction: column;
  flex: 1;
  min-width: 150px;
}

.filter-group label {
  font-weight: 500;
  margin-bottom: 5px;
  color: #2c3e50;
  font-size: 14px;
}

.filter-input {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 14px;
}

.stats-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 15px;
  margin-bottom: 30px;
}

.stat-card {
  background: white;
  padding: 20px;
  border-radius: 8px;
  text-align: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  border-left: 4px solid #3498db;
}

.stat-card:nth-child(2) {
  border-left-color: #f39c12;
}

.stat-card:nth-child(3) {
  border-left-color: #27ae60;
}

.stat-number {
  font-size: 24px;
  font-weight: bold;
  color: #2c3e50;
  margin-bottom: 5px;
}

.stat-label {
  font-size: 12px;
  color: #7f8c8d;
  text-transform: uppercase;
}

.scheduling-list h3 {
  color: #2c3e50;
  margin-bottom: 15px;
  font-size: 18px;
}

.event-card {
  background: white;
  border-radius: 8px;
  padding: 15px;
  margin-bottom: 15px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  border-left: 4px solid #f39c12;
  display: flex;
  justify-content: between;
  align-items: center;
  gap: 15px;
}

.event-card.confirmed {
  border-left-color: #27ae60;
}

.event-card.cancelled {
  border-left-color: #e74c3c;
  opacity: 0.7;
}

.event-info {
  flex: 1;
}

.event-title {
  font-weight: 600;
  color: #2c3e50;
  margin-bottom: 5px;
  font-size: 16px;
}

.event-date, .event-location {
  font-size: 14px;
  color: #7f8c8d;
  margin-bottom: 3px;
  display: flex;
  align-items: center;
  gap: 5px;
}

.event-actions {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 10px;
}

.status-badge {
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 500;
  text-transform: uppercase;
}

.status-badge.confirmed {
  background: #d4edda;
  color: #155724;
}

.status-badge.pending {
  background: #fff3cd;
  color: #856404;
}

.status-badge.cancelled {
  background: #f8d7da;
  color: #721c24;
}

.action-buttons {
  display: flex;
  gap: 8px;
}

.btn-confirm, .btn-cancel {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  font-size: 12px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 5px;
  transition: all 0.3s ease;
}

.btn-confirm {
  background: #27ae60;
  color: white;
}

.btn-confirm:hover:not(:disabled) {
  background: #219a52;
}

.btn-cancel {
  background: #e74c3c;
  color: white;
}

.btn-cancel:hover:not(:disabled) {
  background: #c0392b;
}

.btn-confirm:disabled, .btn-cancel:disabled {
  background: #bdc3c7;
  cursor: not-allowed;
}

.no-events {
  text-align: center;
  padding: 40px;
  color: #7f8c8d;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal {
  background: white;
  padding: 25px;
  border-radius: 8px;
  max-width: 400px;
  width: 90%;
}

.modal h3 {
  margin-bottom: 15px;
  color: #2c3e50;
}

.modal p {
  margin-bottom: 20px;
  color: #7f8c8d;
}

.modal-actions {
  display: flex;
  gap: 10px;
  justify-content: flex-end;
}

.btn-primary {
  background: #3498db;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
}

.btn-secondary {
  background: #95a5a6;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
}

@keyframes slideIn {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

/* Responsividade */
@media (max-width: 768px) {
  .settings-sidebar {
    padding: 15px;
  }
  
  .dashboard-filters {
    flex-direction: column;
  }
  
  .event-card {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .event-actions {
    width: 100%;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
  }
  
  .stats-cards {
    grid-template-columns: 1fr;
  }
}
</style>