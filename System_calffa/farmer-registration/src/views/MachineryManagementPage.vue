<template>
  <div class="machinery-management-page">
    <!-- Page Header -->
    <div class="page-header">
      <div class="header-content">
        <h1 class="page-title">🚜 Machinery Management System</h1>
        <p class="page-subtitle" v-if="isAdminOnly">View machinery inventory across all barangays</p>
        <p class="page-subtitle" v-else-if="isPresidentRole">Manage machinery inventory and monitor bookings for your barangay</p>
        <p class="page-subtitle" v-else>Monitor machinery bookings</p>
      </div>
      <button v-if="isAdminRole" @click="showInventoryModal = true" class="btn-primary">
        <span class="btn-icon">📦</span>
        Machinery Inventory
      </button>
    </div>

    <!-- Stats Overview (Hidden for Admin-Only) -->
    <div v-if="!isAdminOnly" class="stats-grid">
      <div class="stat-card">
        <div class="stat-icon">🚜</div>
        <div class="stat-content">
          <div class="stat-label">Total Machinery</div>
          <div class="stat-value">{{ totalMachinery }}</div>
        </div>
      </div>
      <div class="stat-card stat-success">
        <div class="stat-icon">✅</div>
        <div class="stat-content">
          <div class="stat-label">Available</div>
          <div class="stat-value">{{ availableMachinery }}</div>
        </div>
      </div>
      <div class="stat-card stat-pending">
        <div class="stat-icon">⏳</div>
        <div class="stat-content">
          <div class="stat-label">Pending Bookings</div>
          <div class="stat-value">{{ pendingBookingsCount }}</div>
        </div>
      </div>
      <div class="stat-card stat-info">
        <div class="stat-icon">💰</div>
        <div class="stat-content">
          <div class="stat-label">Total Revenue</div>
          <div class="stat-value">₱{{ formatNumber(totalRevenue) }}</div>
        </div>
      </div>
    </div>

    <!-- Admin Inventory View -->
    <div v-if="isAdminOnly" class="section">
      <h2 class="section-title">📦 Machinery Inventory by Barangay</h2>
      
      <!-- Admin Inventory Filters -->
      <div class="filters-section">
        <div class="filter-group">
          <label class="filter-label">Status</label>
          <select v-model="adminFilters.status" @change="applyAdminFilters" class="filter-select">
            <option value="">All Status</option>
            <option value="Available">Available</option>
            <option value="In Use">In Use</option>
            <option value="Under Maintenance">Under Maintenance</option>
            <option value="Unavailable">Unavailable</option>
          </select>
        </div>
        <div class="filter-group">
          <label class="filter-label">Machinery Type</label>
          <select v-model="adminFilters.machinery_type" @change="applyAdminFilters" class="filter-select">
            <option value="">All Types</option>
            <option v-for="type in distinctMachineryTypes" :key="type" :value="type">
              {{ type }}
            </option>
          </select>
        </div>
        <div class="filter-group">
          <label class="filter-label">Barangay</label>
          <select v-model="adminFilters.barangay_id" @change="applyAdminFilters" class="filter-select">
            <option value="">All Barangays</option>
            <option v-for="barangay in barangays" :key="barangay.id" :value="barangay.id">
              {{ barangay.name }}
            </option>
          </select>
        </div>
      </div>

      <!-- Admin Inventory Table -->
      <div class="inventory-table-container">
        <div class="inventory-actions">
          <button @click="showAddMachineryModal = true" class="btn-success">
            ➕ Add New Machinery
          </button>
        </div>
        <table class="inventory-table">
          <thead>
            <tr>
              <th>ID</th>
              <th>Name</th>
              <th>Type</th>
              <th>Barangay</th>
              <th>💰 Pricing</th>
              <th>Max Capacity</th>
              <th>Status</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="loading">
              <td colspan="8" class="loading-cell">
                <div class="loading-spinner"></div>
                <span>Loading machinery...</span>
              </td>
            </tr>
            <tr v-else-if="filteredInventory.length === 0">
              <td colspan="8" class="empty-cell">No machinery found matching the filters</td>
            </tr>
            <tr v-else v-for="machine in filteredInventory" :key="machine.id">
              <td>{{ machine.id }}</td>
              <td>{{ machine.machinery_name }}</td>
              <td>
                <span class="badge" :class="'badge-' + getMachineryTypeClass(machine.machinery_type)">
                  {{ machine.machinery_type }}
                </span>
              </td>
              <td>
                <span class="barangay-badge">📍 {{ getBarangayName(machine.barangay_id) }}</span>
              </td>
              <td>
                <div class="price-display">
                  <div class="price-row">
                    <span class="price-label">👥 Member:</span>
                    <span class="price-value">₱{{ formatNumber(machine.member_price || machine.price_per_unit) }} {{ machine.unit_type }}</span>
                  </div>
                  <div class="price-row">
                    <span class="price-label">🚫 Non-Member:</span>
                    <span class="price-value">₱{{ formatNumber(machine.non_member_price || (machine.price_per_unit * 1.25)) }} {{ machine.unit_type }}</span>
                  </div>
                </div>
              </td>
              <td>
                <span v-if="machine.max_capacity">{{ machine.max_capacity }} {{ machine.capacity_unit }}</span>
                <span v-else>-</span>
              </td>
              <td>
                <span class="status-badge" :class="'status-' + getStatusClass(machine.status)">
                  {{ machine.status }}
                </span>
              </td>
              <td>
                <div class="action-buttons">
                  <button @click="editMachinery(machine)" class="btn-icon-small" title="Edit">✏️</button>
                  <button @click="deleteMachineryConfirm(machine)" class="btn-icon-small btn-danger" title="Delete">🗑️</button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- President's Machinery Inventory Section -->
    <div v-if="isPresidentRole" class="section">
      <h2 class="section-title">🚜 Machinery Inventory ({{ barangays.find(b => b.id === userBarangayId)?.name || 'Your Barangay' }})</h2>
      
      <div class="inventory-actions standalone-actions">
        <button @click="showAddMachineryModal = true" class="btn-success">
          ➕ Add Machinery
        </button>
      </div>

      <div v-if="inventory.length === 0" class="empty-state">
        <p>No machinery in your barangay yet</p>
      </div>

      <div v-else class="inventory-table-container">
        <table class="inventory-table">
          <thead>
            <tr>
              <th>Name</th>
              <th>Type</th>
              <th>💰 Pricing</th>
              <th>Status</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="machine in inventory" :key="machine.id">
              <td><strong>{{ machine.machinery_name }}</strong></td>
              <td>
                <span :class="['badge', `badge-${getMachineryTypeClass(machine.machinery_type)}`]">
                  {{ machine.machinery_type }}
                </span>
              </td>
              <td>
                <div class="price-display">
                  <div class="price-row">
                    <span class="price-label">👥 Member:</span>
                    <span class="price-value">₱{{ formatNumber(machine.member_price || machine.price_per_unit) }}</span>
                  </div>
                  <div class="price-row">
                    <span class="price-label">🚫 Non-Member:</span>
                    <span class="price-value">₱{{ formatNumber(machine.non_member_price || (machine.price_per_unit * 1.25)) }}</span>
                  </div>
                </div>
              </td>
              <td>
                <span :class="['status-badge', `status-${getStatusClass(machine.status)}`]">
                  {{ machine.status }}
                </span>
              </td>
              <td class="actions-cell">
                <button @click="editMachinery(machine)" class="btn-sm btn-info" title="Edit">
                  ✏️
                </button>
                <button @click="deleteMachineryConfirm(machine)" class="btn-sm btn-danger" title="Delete">
                  🗑️
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- All Bookings Table -->
    <div v-if="!isAdminOnly" class="section">
      <h2 class="section-title">📋 Machinery Bookings</h2>
      
      <!-- Filters -->
      <div class="filters-section">
        <div class="filter-group">
          <label class="filter-label">Status</label>
          <select v-model="filters.status" @change="applyFilters" class="filter-select">
            <option value="">All Status</option>
            <option value="Pending">Pending</option>
            <option value="Approved">Approved</option>
            <option value="Rejected">Rejected</option>
            <option value="Completed">Completed</option>
            <option value="Cancelled">Cancelled</option>
          </select>
        </div>
        <div class="filter-group">
          <label class="filter-label">Machinery Type</label>
          <select v-model="filters.machinery_type" @change="applyFilters" class="filter-select">
            <option value="">All Types</option>
            <option v-for="type in distinctMachineryTypes" :key="type" :value="type">
              {{ type }}
            </option>
          </select>
        </div>
      </div>

      <!-- Bookings Table -->
      <div class="table-container">
        <table class="bookings-table">
          <thead>
            <tr>
              <th>ID</th>
              <th>Farmer</th>
              <th>Machinery</th>
              <th>Date</th>
              <th>Location</th>
              <th>Area/Qty</th>
              <th>Total</th>
              <th>Status</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr v-if="loading">
              <td colspan="9" class="loading-cell">
                <div class="loading-spinner"></div>
                <span>Loading bookings...</span>
              </td>
            </tr>
            <tr v-else-if="bookings.length === 0">
              <td colspan="9" class="empty-cell">
                No bookings found.
              </td>
            </tr>
            <tr v-else v-for="booking in bookings" :key="booking.id">
              <td>{{ booking.id }}</td>
              <td>
                <div class="farmer-info">
                  <strong>{{ booking.farmer_name }}</strong>
                  <small>{{ booking.reference_number }}</small>
                </div>
              </td>
              <td>
                <div class="machinery-info">
                  <strong>{{ booking.machinery_name }}</strong>
                  <span class="badge" :class="'badge-' + getMachineryTypeClass(booking.machinery_type)">
                    {{ booking.machinery_type }}
                  </span>
                </div>
              </td>
              <td>{{ formatDate(booking.booking_date) }}</td>
              <td>{{ booking.service_location }}</td>
              <td>{{ booking.area_size }} {{ booking.area_unit }}</td>
              <td class="price-cell">₱{{ formatNumber(booking.total_price) }}</td>
              <td>
                <span class="status-badge" :class="'status-' + getBookingStatusClass(booking.status)">
                  {{ booking.status }}
                </span>
              </td>
              <td>
                <button @click="viewBooking(booking)" class="btn-icon-small" title="View Details">
                  👁️
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Inventory Modal (Hidden for Admin) -->
    <div v-if="showInventoryModal" class="modal-overlay" @click.self="closeModals">
      <div class="modal-content modal-xlarge">
        <div class="modal-header">
          <h2>📦 Machinery Inventory Management</h2>
          <button @click="closeModals" class="modal-close">✕</button>
        </div>
        <div class="modal-body">
          <div class="inventory-actions">
            <button @click="showAddMachineryModal = true; showInventoryModal = false" class="btn-success">
              ➕ Add New Machinery
            </button>
          </div>

          <!-- Inventory Table -->
          <div class="inventory-table-container">
            <table class="inventory-table">
              <thead>
                <tr>
                  <th>ID</th>
                  <th>Name</th>
                  <th>Type</th>
                  <th>Price</th>
                  <th>Max Capacity</th>
                  <th>Status</th>
                  <th>Actions</th>
                </tr>
              </thead>
              <tbody>
                <tr v-if="inventory.length === 0">
                  <td colspan="7" class="empty-cell">No machinery in inventory</td>
                </tr>
                <tr v-else v-for="machine in inventory" :key="machine.id">
                  <td>{{ machine.id }}</td>
                  <td>{{ machine.machinery_name }}</td>
                  <td>
                    <span class="badge" :class="'badge-' + getMachineryTypeClass(machine.machinery_type)">
                      {{ machine.machinery_type }}
                    </span>
                  </td>
                  <td>₱{{ formatNumber(machine.price_per_unit) }} {{ machine.unit_type }}</td>
                  <td>
                    <span v-if="machine.max_capacity">{{ machine.max_capacity }} {{ machine.capacity_unit }}</span>
                    <span v-else>-</span>
                  </td>
                  <td>
                    <span class="status-badge" :class="'status-' + getStatusClass(machine.status)">
                      {{ machine.status }}
                    </span>
                  </td>
                  <td>
                    <div class="action-buttons">
                      <button @click="editMachinery(machine)" class="btn-icon-small" title="Edit">✏️</button>
                      <button @click="deleteMachineryConfirm(machine)" class="btn-icon-small btn-danger" title="Delete">🗑️</button>
                    </div>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>

    <!-- Add/Edit Machinery Modal -->
    <div v-if="showAddMachineryModal || showEditMachineryModal" class="modal-overlay" @click.self="closeModals">
      <div class="modal-content">
        <div class="modal-header">
          <h2>{{ showEditMachineryModal ? 'Edit Machinery' : 'Add New Machinery' }}</h2>
          <button @click="closeModals" class="modal-close">✕</button>
        </div>
        <div class="modal-body">
          <form @submit.prevent="showEditMachineryModal ? updateMachinery() : addMachinery()">
            <div class="form-group barangay-assignment-group">
              <div class="barangay-warning">
                <span class="warning-icon">⚠️</span>
                <span v-if="isPresidentRole">Machinery assigned to your barangay only</span>
                <span v-else>Barangay Assignment is Required</span>
              </div>
              
              <!-- For Admin: Show dropdown for selection -->
              <template v-if="!isPresidentRole">
                <label class="form-label barangay-label">📍 Assign to Barangay *</label>
                
                <div v-if="barangays.length === 0" class="barangay-loading">
                  <div class="spinner-small"></div>
                  Loading barangays...
                </div>
                
                <select 
                  v-else
                  v-model="machineryForm.barangay_id" 
                  class="form-input barangay-select-emphasized" 
                  required
                  @change="handleBarangayChange">
                  <option value="">-- SELECT A BARANGAY --</option>
                  <option v-for="barangay in barangays" :key="barangay.id" :value="barangay.id">
                    {{ barangay.name }}
                  </option>
                </select>
                
                <div v-if="machineryForm.barangay_id" class="barangay-selected">
                  ✅ Barangay assigned: {{ getBarangayName(machineryForm.barangay_id) }}
                </div>
                
                <small class="form-hint barangay-hint">This machinery will belong to and be managed by the selected barangay only</small>
              </template>

              <!-- For President: Show read-only barangay info -->
              <template v-else>
                <label class="form-label barangay-label">📍 Your Barangay</label>
                <div class="barangay-read-only">
                  <div class="barangay-info">
                    {{ getBarangayName(userBarangayId) }}
                  </div>
                  <small class="form-hint">All machinery will be assigned to your barangay only</small>
                </div>
              </template>
            </div>

            <div class="form-group">
              <label class="form-label">Machinery Name *</label>
              <input v-model="machineryForm.machinery_name" type="text" class="form-input" required />
            </div>

            <div class="form-group">
              <label class="form-label">Machinery Type *</label>
              <input v-model="machineryForm.machinery_type" type="text" class="form-input" required placeholder="e.g., Harvester, Dryer, Tractor, etc." />
              <small class="form-hint">Enter any machinery type - not limited to predefined options</small>
            </div>

            <div class="form-group">
              <label class="form-label">Description</label>
              <textarea v-model="machineryForm.description" class="form-input" rows="3"></textarea>
            </div>

            <div class="form-row">
              <div class="form-group">
                <label class="form-label">💰 Member Price *</label>
                <input v-model.number="machineryForm.member_price" type="number" step="0.01" min="0.01" class="form-input" required placeholder="e.g., 5000" />
                <small class="form-hint">Price for barangay/association members</small>
              </div>
              <div class="form-group">
                <label class="form-label">� Non-Member Price *</label>
                <input v-model.number="machineryForm.non_member_price" type="number" step="0.01" min="0.01" class="form-input" required placeholder="e.g., 6250" />
                <small class="form-hint">Price for non-members (typically 20-30% higher)</small>
              </div>
            </div>

            <div class="form-row">
              <div class="form-group">
                <label class="form-label">Unit Type *</label>
                <input v-model="machineryForm.unit_type" type="text" class="form-input" required placeholder="e.g., per hectare, per load" />
              </div>
            </div>

            <div class="form-row">
              <div class="form-group">
                <label class="form-label">Max Capacity</label>
                <input v-model.number="machineryForm.max_capacity" type="number" step="0.01" min="0" class="form-input" placeholder="Optional" />
              </div>
              <div class="form-group">
                <label class="form-label">Capacity Unit</label>
                <input v-model="machineryForm.capacity_unit" type="text" class="form-input" placeholder="e.g., hectares, loads" />
              </div>
            </div>

            <div class="form-group">
              <label class="form-label">Status *</label>
              <select v-model="machineryForm.status" class="form-input" required>
                <option value="Available">Available</option>
                <option value="In Use">In Use</option>
                <option value="Under Maintenance">Under Maintenance</option>
                <option value="Unavailable">Unavailable</option>
              </select>
            </div>

            <!-- Machinery Picture Upload -->
            <div class="form-group">
              <label class="form-label">📷 Machinery Picture</label>
              <div class="picture-upload-section">
                <div v-if="machineryForm.machinery_picture && machineryForm.machinery_picture.trim() !== ''" class="picture-preview">
                  <img 
                    :src="getImageUrl(machineryForm.machinery_picture)" 
                    alt="Machinery preview" 
                    class="preview-image"
                    @error="handleImageError"
                    @load="handleImageLoad"
                  />
                  <button type="button" @click.prevent="removeMachineryPicture()" class="btn-remove-picture">
                    🗑️ Remove
                  </button>
                </div>
                <div v-else class="picture-placeholder">
                  <div class="placeholder-icon">🖼️</div>
                  <p>No image uploaded</p>
                </div>
                <input 
                  type="file" 
                  ref="machineryPictureInput" 
                  @change="handleMachineryPictureChange" 
                  accept="image/*" 
                  class="file-input-hidden"
                />
                <button type="button" @click.prevent="$refs.machineryPictureInput.click()" class="btn-upload-picture">
                  ⬆️ Upload Picture
                </button>
              </div>
              <small class="form-hint">JPG, PNG, GIF or WebP (Max 10MB)</small>
            </div>

            <div class="modal-actions">
              <button type="button" @click="closeModals" class="btn-secondary">Cancel</button>
              <button type="submit" class="btn-primary" :disabled="loading">
                {{ loading ? 'Saving...' : (showEditMachineryModal ? 'Update' : 'Add') }}
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>

    <!-- View Booking Modal -->
    <div v-if="showViewBookingModal && selectedBooking" class="modal-overlay" @click.self="closeModals">
      <div class="modal-content modal-large">
        <div class="modal-header">
          <h2>📋 Booking Details #{{ selectedBooking.id }}</h2>
          <button @click="closeModals" class="modal-close">✕</button>
        </div>
        <div class="modal-body">
          <div class="booking-details">
            <div class="detail-section">
              <h3>Farmer Information</h3>
              <div class="details-grid">
                <div class="detail-item"><label>Name:</label><span>{{ selectedBooking.farmer_name }}</span></div>
                <div class="detail-item"><label>Reference:</label><span>{{ selectedBooking.reference_number }}</span></div>
                <div class="detail-item" v-if="selectedBooking.farmer_phone"><label>Phone:</label><span>{{ selectedBooking.farmer_phone }}</span></div>
              </div>
            </div>

            <div class="detail-section">
              <h3>Booking Information</h3>
              <div class="details-grid">
                <div class="detail-item"><label>Machinery:</label><span>{{ selectedBooking.machinery_name }}</span></div>
                <div class="detail-item"><label>Type:</label><span class="badge" :class="'badge-' + getMachineryTypeClass(selectedBooking.machinery_type)">{{ selectedBooking.machinery_type }}</span></div>
                <div class="detail-item"><label>Date:</label><span>{{ formatDate(selectedBooking.booking_date) }}</span></div>
                <div class="detail-item"><label>Location:</label><span>{{ selectedBooking.service_location }}</span></div>
                <div class="detail-item"><label>Area/Quantity:</label><span>{{ selectedBooking.area_size }} {{ selectedBooking.area_unit }}</span></div>
                <div class="detail-item"><label>Total Price:</label><strong class="price-highlight">₱{{ formatNumber(selectedBooking.total_price) }}</strong></div>
                <div class="detail-item"><label>Status:</label><span class="status-badge" :class="'status-' + getBookingStatusClass(selectedBooking.status)">{{ selectedBooking.status }}</span></div>
              </div>
            </div>

            <div class="detail-section" v-if="selectedBooking.approved_by_name">
              <h3>Approval Information</h3>
              <div class="details-grid">
                <div class="detail-item"><label>Approved By:</label><span>{{ selectedBooking.approved_by_name }}</span></div>
                <div class="detail-item" v-if="selectedBooking.approved_date"><label>Date:</label><span>{{ formatDateTime(selectedBooking.approved_date) }}</span></div>
              </div>
            </div>

            <div class="detail-section" v-if="selectedBooking.notes">
              <h3>Notes</h3>
              <p class="notes-text">{{ selectedBooking.notes }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Delete Confirmation Modal -->
    <div v-if="showDeleteModal" class="modal-overlay" @click.self="closeModals">
      <div class="modal-content modal-small">
        <div class="modal-header">
          <h2>⚠️ Confirm Delete</h2>
          <button @click="closeModals" class="modal-close">✕</button>
        </div>
        <div class="modal-body">
          <p>Delete <strong>{{ machineryToDelete?.machinery_name }}</strong>?</p>
          <p class="warning-text">This action cannot be undone.</p>
          <div class="modal-actions">
            <button @click="closeModals" class="btn-secondary">Cancel</button>
            <button @click="deleteMachinery" class="btn-danger" :disabled="loading">Delete</button>
          </div>
        </div>
      </div>
    </div>

    <!-- Alerts -->
    <div v-if="validationError" class="alert alert-warning">
      {{ validationError }}
      <button @click="validationError = ''" class="alert-close">✕</button>
    </div>
    <div v-if="error" class="alert alert-error">
      {{ error }}
      <button @click="clearError" class="alert-close">✕</button>
    </div>
    <div v-if="successMessage" class="alert alert-success">
      {{ successMessage }}
      <button @click="successMessage = ''" class="alert-close">✕</button>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue'
import { useMachineryStore } from '../stores/machineryStore'
import { useAuthStore } from '../stores/authStore'

export default {
  name: 'MachineryManagementPage',
  setup() {
    const machineryStore = useMachineryStore()
    const authStore = useAuthStore()

    const showInventoryModal = ref(false)
    const showAddMachineryModal = ref(false)
    const showEditMachineryModal = ref(false)
    const showViewBookingModal = ref(false)
    const showDeleteModal = ref(false)
    const machineryToDelete = ref(null)
    const successMessage = ref('')
    const validationError = ref('')
    const filters = ref({ status: '', machinery_type: '' })

    const machineryForm = ref({
      machinery_name: '', machinery_type: '', description: '',
      member_price: '', non_member_price: '', price_per_unit: '', unit_type: '', max_capacity: '',
      capacity_unit: '', status: 'Available', created_by: null, barangay_id: '', machinery_picture: ''
    })
    
    const currentPictureFile = ref(null)
    const machineryPictureInput = ref(null)

    // Helper function to construct correct image URL
    const getImageUrl = (imagePath) => {
      if (!imagePath) return ''
      
      // If it's a data URL (from file input), return as-is
      if (imagePath.startsWith('data:')) {
        return imagePath
      }
      
      // If it's a server path, construct full backend URL
      if (imagePath.startsWith('/uploads/')) {
        // In development, construct the backend URL
        const apiBaseUrl = import.meta.env.VITE_API_URL || 'http://localhost:3000'
        return `${apiBaseUrl}${imagePath}`
      }
      
      // Otherwise return as-is
      return imagePath
    }

    const inventory = computed(() => machineryStore.inventory)
    const bookings = computed(() => machineryStore.bookings)
    const loading = computed(() => machineryStore.loading)
    const error = computed(() => machineryStore.error)
    const stats = computed(() => machineryStore.stats)
    const selectedBooking = computed(() => machineryStore.selectedBooking)
    const distinctMachineryTypes = computed(() => machineryStore.distinctMachineryTypes)
    const barangays = computed(() => machineryStore.barangays)
    const isAdminRole = computed(() => {
      const role = authStore.currentUser?.role
      return role === 'admin' || role === 'president'
    })
    const isAdminOnly = computed(() => authStore.currentUser?.role === 'admin')
    const isPresidentRole = computed(() => authStore.currentUser?.role === 'president')
    const userBarangayId = computed(() => authStore.currentUser?.barangay_id)

    const adminFilters = ref({ status: '', machinery_type: '', barangay_id: '' })

    const filteredInventory = computed(() => {
      if (!inventory.value) return []
      return inventory.value.filter(machine => {
        const statusMatch = !adminFilters.value.status || machine.status === adminFilters.value.status
        const typeMatch = !adminFilters.value.machinery_type || machine.machinery_type === adminFilters.value.machinery_type
        const barangayMatch = !adminFilters.value.barangay_id || machine.barangay_id === parseInt(adminFilters.value.barangay_id)
        return statusMatch && typeMatch && barangayMatch
      })
    })

    const applyAdminFilters = () => {
      // Filters are applied reactively through computed property
    }

    const handleBarangayChange = (event) => {
      // Ensure barangay_id is stored as a number, not a string
      const value = event.target.value
      machineryForm.value.barangay_id = value ? parseInt(value) : ''
      console.log('Barangay selected and converted:', machineryForm.value.barangay_id)
    }

    const totalMachinery = computed(() => {
      if (!inventory.value) return 0
      return inventory.value.length
    })

    const availableMachinery = computed(() => {
      if (!inventory.value) return 0
      return inventory.value.filter(m => m.status === 'Available').length
    })

    const pendingBookingsCount = computed(() => {
      return bookings.value.filter(b => b.status === 'Pending').length
    })

    const totalRevenue = computed(() => {
      if (!bookings.value || bookings.value.length === 0) return 0
      // Sum revenue from completed bookings only
      return bookings.value
        .filter(b => b.status === 'Completed')
        .reduce((sum, b) => sum + (parseFloat(b.total_price) || 0), 0)
    })

    const loadData = async () => {
      try {
        await Promise.all([
          machineryStore.fetchInventory(),
          machineryStore.fetchBookings(filters.value),
          machineryStore.fetchStats(),
          machineryStore.fetchBarangays()
        ])
      } catch (error) {
        console.error('Error loading data:', error)
      }
    }

    const applyFilters = () => {
      machineryStore.fetchBookings(filters.value)
    }

    const addMachinery = async () => {
      try {
        // For presidents, automatically use their barangay
        let barangayId = machineryForm.value.barangay_id
        if (isPresidentRole.value) {
          barangayId = userBarangayId.value
        } else {
          // For admins, validate barangay is selected
          if (!machineryForm.value.barangay_id || machineryForm.value.barangay_id === '') {
            validationError.value = '⚠️ Please select a Barangay for this machinery'
            setTimeout(() => validationError.value = '', 5000)
            return
          }
          barangayId = typeof machineryForm.value.barangay_id === 'string' 
            ? parseInt(machineryForm.value.barangay_id) 
            : machineryForm.value.barangay_id
        }
        
        const memberPrice = parseFloat(machineryForm.value.member_price) || 0
        const nonMemberPrice = parseFloat(machineryForm.value.non_member_price) || 0
        
        const data = {
          machinery_name: machineryForm.value.machinery_name.trim(),
          machinery_type: machineryForm.value.machinery_type.trim(),
          description: machineryForm.value.description ? machineryForm.value.description.trim() : null,
          price_per_unit: memberPrice,  // For backward compatibility
          member_price: memberPrice,
          non_member_price: nonMemberPrice,
          unit_type: machineryForm.value.unit_type.trim(),
          max_capacity: machineryForm.value.max_capacity && machineryForm.value.max_capacity !== '' 
            ? parseFloat(machineryForm.value.max_capacity) 
            : null,
          capacity_unit: machineryForm.value.capacity_unit && machineryForm.value.capacity_unit.trim() !== '' 
            ? machineryForm.value.capacity_unit.trim() 
            : null,
          status: machineryForm.value.status,
          created_by: authStore.currentUser?.id || null,
          barangay_id: barangayId  // Auto-set for president, admin-selected for admin
        }
        
        console.log('Submitting machinery data:', data)
        const result = await machineryStore.addMachinery(data)
        
        // Upload picture if one was selected
        if (result && (result.id || result.machinery_id) && currentPictureFile.value) {
          const machineId = result.id || result.machinery_id
          await uploadMachineryPicture(machineId)
        }
        
        successMessage.value = 'Machinery added successfully!'
        closeModals()
        resetForm()
        await loadData()
      } catch (error) {
        console.error('Error adding machinery:', error)
        // Error is already set in store, no need to catch it here
      }
    }

    const editMachinery = (machine) => {
      machineryForm.value = { ...machine }
      // Ensure barangay_id is properly initialized for the form
      if (!machineryForm.value.barangay_id) {
        machineryForm.value.barangay_id = ''
      }
      showEditMachineryModal.value = true
      showInventoryModal.value = false
    }

    const updateMachinery = async () => {
      try {
        // For presidents, automatically use their barangay
        let barangayId = machineryForm.value.barangay_id
        if (isPresidentRole.value) {
          barangayId = userBarangayId.value
        } else {
          // For admins, validate barangay is selected
          if (!machineryForm.value.barangay_id || machineryForm.value.barangay_id === '') {
            validationError.value = '⚠️ Please select a Barangay for this machinery'
            setTimeout(() => validationError.value = '', 5000)
            return
          }
          barangayId = typeof machineryForm.value.barangay_id === 'string' 
            ? parseInt(machineryForm.value.barangay_id) 
            : machineryForm.value.barangay_id
        }

        validationError.value = ''
        
        const memberPrice = parseFloat(machineryForm.value.member_price) || 0
        const nonMemberPrice = parseFloat(machineryForm.value.non_member_price) || 0
        
        const data = {
          machinery_name: machineryForm.value.machinery_name.trim(),
          machinery_type: machineryForm.value.machinery_type.trim(),
          description: machineryForm.value.description ? machineryForm.value.description.trim() : null,
          price_per_unit: memberPrice,  // For backward compatibility
          member_price: memberPrice,
          non_member_price: nonMemberPrice,
          unit_type: machineryForm.value.unit_type.trim(),
          max_capacity: machineryForm.value.max_capacity && machineryForm.value.max_capacity !== '' 
            ? parseFloat(machineryForm.value.max_capacity) 
            : null,
          capacity_unit: machineryForm.value.capacity_unit && machineryForm.value.capacity_unit.trim() !== '' 
            ? machineryForm.value.capacity_unit.trim() 
            : null,
          status: machineryForm.value.status,
          barangay_id: barangayId  // Auto-set for president, admin-selected for admin
        }
        
        console.log('Updating machinery data:', data)
        await machineryStore.updateMachinery(machineryForm.value.id, data)
        
        // Upload picture if one was selected
        if (currentPictureFile.value && machineryForm.value.id) {
          await uploadMachineryPicture(machineryForm.value.id)
        }
        
        successMessage.value = 'Machinery updated successfully!'
        closeModals()
        resetForm()
        await loadData()
      } catch (error) {
        console.error('Error updating machinery:', error)
        // Error is already set in store
      }
    }

    const deleteMachineryConfirm = (machine) => {
      machineryToDelete.value = machine
      showDeleteModal.value = true
      showInventoryModal.value = false
    }

    const deleteMachinery = async () => {
      try {
        await machineryStore.deleteMachinery(machineryToDelete.value.id)
        successMessage.value = 'Machinery deleted successfully!'
        closeModals()
        await loadData()
      } catch (error) {
        console.error('Error deleting machinery:', error)
        // Error is already set in store
      }
    }

    const viewBooking = async (booking) => {
      try {
        await machineryStore.getBookingDetails(booking.id)
        showViewBookingModal.value = true
      } catch (error) {
        console.error('Error viewing booking:', error)
      }
    }

    const closeModals = () => {
      showInventoryModal.value = false
      showAddMachineryModal.value = false
      showEditMachineryModal.value = false
      showViewBookingModal.value = false
      showDeleteModal.value = false
      machineryToDelete.value = null
      validationError.value = ''
      machineryStore.clearSelection()
    }

    const resetForm = () => {
      machineryForm.value = {
        machinery_name: '', machinery_type: '', description: '',
        member_price: '', non_member_price: '', price_per_unit: '', unit_type: '', max_capacity: '',
        capacity_unit: '', status: 'Available', created_by: null, barangay_id: '', machinery_picture: ''
      }
      currentPictureFile.value = null
      if (machineryPictureInput.value) {
        machineryPictureInput.value.value = ''
      }
    }

    const handleMachineryPictureChange = async (event) => {
      try {
        const file = event.target.files[0]
        if (!file) return
        
        console.log('📸 Picture selected:', file.name, file.type, file.size, 'bytes');
        
        // Validate file size (10MB max)
        if (file.size > 10 * 1024 * 1024) {
          validationError.value = '⚠️ File size must be less than 10MB'
          setTimeout(() => validationError.value = '', 5000)
          return
        }

        // Validate file type
        const allowedTypes = ['image/jpeg', 'image/png', 'image/gif', 'image/webp']
        if (!allowedTypes.includes(file.type)) {
          validationError.value = '⚠️ Only JPEG, PNG, GIF, or WebP images are allowed'
          setTimeout(() => validationError.value = '', 5000)
          return
        }

        // Create preview
        const reader = new FileReader()
        reader.onload = (e) => {
          console.log('🖼️ Preview created, size:', e.target.result.length, 'bytes');
          machineryForm.value.machinery_picture = e.target.result
        }
        reader.onerror = (e) => {
          console.error('❌ Error reading file:', e);
          validationError.value = '⚠️ Error reading image file'
          setTimeout(() => validationError.value = '', 5000)
        }
        reader.readAsDataURL(file)
        
        // Store file for later upload
        currentPictureFile.value = file
        console.log('✓ File ready for upload');
      } catch (error) {
        console.error('Error handling picture change:', error)
        validationError.value = '⚠️ Error reading image file'
        setTimeout(() => validationError.value = '', 5000)
      }
    }

    const removeMachineryPicture = () => {
      console.log('🗑️ Removing machinery picture...');
      machineryForm.value.machinery_picture = '';
      currentPictureFile.value = null;
      if (machineryPictureInput.value) {
        machineryPictureInput.value.value = '';
      }
      console.log('✓ Picture removed from form');
    }

    const handleImageError = (event) => {
      console.warn('⚠️ Failed to load image:', event.target.src);
      console.warn('This may be a CORS or file path issue');
    }

    const handleImageLoad = (event) => {
      console.log('✅ Image loaded successfully:', event.target.src);
    }

    const uploadMachineryPicture = async (machineryId) => {
      if (!currentPictureFile.value) {
        console.log('No picture file to upload');
        return true;
      }
      
      try {
        console.log('🖼️ Starting picture upload for machinery:', machineryId);
        console.log('File:', currentPictureFile.value.name, currentPictureFile.value.size, 'bytes');
        
        const formData = new FormData();
        formData.append('machinery_picture', currentPictureFile.value);
        
        const token = authStore.token;
        if (!token) {
          throw new Error('No authentication token found');
        }
        
        const apiBaseUrl = import.meta.env.VITE_API_URL || 'http://localhost:3000';
        const uploadUrl = `${apiBaseUrl}/api/machinery/inventory/${machineryId}/picture`;
        console.log('📤 Uploading to:', uploadUrl);
        const response = await fetch(uploadUrl, {
          method: 'POST',
          headers: {
            'Authorization': `Bearer ${token}`
          },
          body: formData
        });
        
        console.log('📥 Upload response status:', response.status);
        
        if (!response.ok) {
          const errorData = await response.json();
          throw new Error(errorData.message || `Picture upload failed with status ${response.status}`);
        }
        
        const uploadResult = await response.json();
        console.log('✅ Upload successful:', uploadResult);
        
        currentPictureFile.value = null;
        successMessage.value = '✅ Picture uploaded successfully!';
        setTimeout(() => successMessage.value = '', 3000);
        return true;
      } catch (error) {
        console.error('❌ Error uploading picture:', error);
        validationError.value = `⚠️ Picture upload failed: ${error.message}`;
        setTimeout(() => validationError.value = '', 5000);
        return false;
      }
    }

    const clearError = () => machineryStore.clearError()

    const getMachineryTypeClass = (type) => ({
      'Harvester': 'primary', 'Dryer': 'warning',
      'Hauling Track': 'info', 'Tractor': 'success'
    }[type] || 'default')

    const getStatusClass = (status) => ({
      'Available': 'success', 'In Use': 'info',
      'Under Maintenance': 'warning', 'Unavailable': 'danger'
    }[status] || 'default')

    const getBookingStatusClass = (status) => ({
      'Pending': 'warning', 'Approved': 'success',
      'Completed': 'info', 'Rejected': 'danger', 'Cancelled': 'default'
    }[status] || 'default')

    const formatNumber = (num) => new Intl.NumberFormat('en-PH').format(num)
    const formatDate = (date) => new Date(date).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
    const formatDateTime = (dt) => new Date(dt).toLocaleString('en-US', { year: 'numeric', month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' })
    
    const getBarangayName = (barangayId) => {
      if (!barangayId) return ''
      const barangay = barangays.value.find(b => b.id === parseInt(barangayId))
      return barangay ? barangay.name : ''
    }

    onMounted(() => loadData())

    // Auto-set barangay for president when opening add modal
    watch(showAddMachineryModal, (isOpen) => {
      if (isOpen && isPresidentRole.value) {
        machineryForm.value.barangay_id = userBarangayId.value
      }
    })

    return {
      showInventoryModal, showAddMachineryModal, showEditMachineryModal,
      showViewBookingModal, showDeleteModal, machineryToDelete,
      successMessage, validationError, filters, adminFilters, machineryForm, inventory, bookings,
      loading, error, selectedBooking, distinctMachineryTypes,
      totalMachinery, availableMachinery, barangays, isAdminRole, isAdminOnly,
      pendingBookingsCount, totalRevenue, applyFilters, applyAdminFilters,
      filteredInventory, handleBarangayChange, isPresidentRole, userBarangayId,
      addMachinery, editMachinery, updateMachinery, deleteMachineryConfirm,
      deleteMachinery, viewBooking, closeModals, clearError, loadData,
      getMachineryTypeClass, getStatusClass, getBookingStatusClass,
      getBarangayName, formatNumber, formatDate, formatDateTime,
      handleMachineryPictureChange, removeMachineryPicture, uploadMachineryPicture,
      handleImageError, handleImageLoad, machineryPictureInput, currentPictureFile, resetForm,
      getImageUrl
    }
  }
}
</script>

<style scoped>
.machinery-management-page {
  --surface-1: #1d2b21;
  --surface-2: #24372b;
  --surface-3: #2a3f32;
  --line-soft: rgba(255, 255, 255, 0.1);
  --line-strong: rgba(255, 255, 255, 0.18);
  --text-main: #eefde6;
  --text-muted: rgba(220, 238, 211, 0.76);
  --text-soft: rgba(220, 238, 211, 0.62);
  --success: #34d399;
  --warning: #86efac;
  --danger: #f87171;
  --info: #60a5fa;
  min-height: 100vh;
  max-width: 1440px;
  margin: 0 auto;
  padding: 28px;
  font-family: 'Inter', 'Segoe UI', system-ui, sans-serif;
  background: linear-gradient(145deg, #0f1712 0%, #132119 22%, #1a2b20 45%, #243b2c 72%, #2f4a38 100%);
  position: relative;
  overflow-x: hidden;
}

.machinery-management-page::before,
.machinery-management-page::after {
  content: '';
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
}

.machinery-management-page::before {
  background:
    radial-gradient(ellipse 80% 50% at 10% 90%, rgba(17, 94, 41, 0.18) 0%, transparent 60%),
    radial-gradient(ellipse 70% 50% at 90% 10%, rgba(234, 179, 8, 0.08) 0%, transparent 60%);
}

.machinery-management-page::after {
  background:
    radial-gradient(circle at 92% 8%, rgba(250, 204, 21, 0.12) 0%, transparent 22%),
    radial-gradient(circle at 8% 88%, rgba(74, 222, 128, 0.12) 0%, transparent 20%);
}

.machinery-management-page > * {
  position: relative;
  z-index: 1;
}

.page-header,
.section {
  background: var(--surface-1);
  border: 1px solid var(--line-soft);
  border-radius: 24px;
  box-shadow:
    16px 16px 30px rgba(8, 14, 10, 0.55),
    -14px -14px 28px rgba(42, 61, 46, 0.5),
    inset 1px 1px 0 rgba(255, 255, 255, 0.08),
    inset -1px -1px 0 rgba(0, 0, 0, 0.35);
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 20px;
  margin-bottom: 26px;
  padding: 28px 32px;
}

.header-content {
  flex: 1;
  min-width: 0;
}

.page-title {
  margin: 0 0 8px;
  font-size: 34px;
  line-height: 1.05;
  font-weight: 900;
  letter-spacing: -0.8px;
  color: var(--text-main);
  text-shadow: 0 2px 16px rgba(0, 0, 0, 0.18);
}

.page-subtitle {
  margin: 0;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-muted);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 18px;
  margin-bottom: 26px;
}

.stat-card {
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 22px 22px 20px;
  border-radius: 18px;
  background: #202f24;
  border: 1px solid var(--line-soft);
  box-shadow:
    12px 12px 22px rgba(8, 13, 10, 0.5),
    -10px -10px 20px rgba(44, 63, 48, 0.48),
    inset 1px 1px 0 rgba(255, 255, 255, 0.07),
    inset -1px -1px 0 rgba(0, 0, 0, 0.35);
  transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
}

.stat-card::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(120deg, transparent 30%, rgba(255, 255, 255, 0.08) 50%, transparent 70%);
  opacity: 0;
  transition: opacity 0.25s ease;
  pointer-events: none;
}

.stat-card:hover {
  transform: translateY(-5px);
  border-color: var(--line-strong);
  box-shadow:
    16px 16px 28px rgba(7, 12, 9, 0.58),
    -12px -12px 22px rgba(45, 66, 50, 0.56),
    inset 1px 1px 0 rgba(255, 255, 255, 0.11),
    inset -1px -1px 0 rgba(0, 0, 0, 0.4);
}

.stat-card:hover::after {
  opacity: 1;
}

.stat-card:first-child {
  border-left: 3px solid var(--success);
}

.stat-success {
  border-left: 3px solid var(--success);
}

.stat-pending {
  border-left: 3px solid var(--warning);
}

.stat-info {
  border-left: 3px solid var(--info);
}

.stat-icon {
  width: 58px;
  height: 58px;
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 16px;
  font-size: 28px;
  background: linear-gradient(135deg, rgba(74, 222, 128, 0.25), rgba(22, 163, 74, 0.45));
  box-shadow: 0 4px 14px rgba(74, 222, 128, 0.2);
}

.stat-success .stat-icon {
  background: linear-gradient(135deg, rgba(74, 222, 128, 0.25), rgba(22, 163, 74, 0.45));
}

.stat-pending .stat-icon {
  background: linear-gradient(135deg, rgba(251, 191, 36, 0.24), rgba(217, 119, 6, 0.42));
  box-shadow: 0 4px 14px rgba(251, 191, 36, 0.2);
}

.stat-info .stat-icon {
  background: linear-gradient(135deg, rgba(96, 165, 250, 0.24), rgba(37, 99, 235, 0.42));
  box-shadow: 0 4px 14px rgba(96, 165, 250, 0.2);
}

.stat-content {
  min-width: 0;
}

.stat-label {
  margin-bottom: 6px;
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: var(--text-soft);
}

.stat-value {
  font-size: 30px;
  line-height: 1;
  font-weight: 900;
  letter-spacing: -0.4px;
  color: var(--text-main);
}

.section {
  margin-bottom: 28px;
  padding: 26px 28px 28px;
}

.section-title {
  margin: 0 0 18px;
  font-size: 24px;
  font-weight: 800;
  line-height: 1.2;
  letter-spacing: -0.4px;
  color: var(--text-main);
}

.filters-section {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 16px;
  margin-bottom: 20px;
  padding: 18px;
  background: var(--surface-2);
  border: 1px solid var(--line-soft);
  border-radius: 18px;
  box-shadow:
    inset 1px 1px 0 rgba(255, 255, 255, 0.06),
    inset -1px -1px 0 rgba(0, 0, 0, 0.25);
}

.filter-group {
  min-width: 0;
}

.filter-label,
.form-label {
  display: block;
  margin-bottom: 8px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.8px;
  text-transform: uppercase;
  color: var(--text-muted);
}

.filter-select,
.form-input {
  width: 100%;
  min-height: 46px;
  padding: 12px 14px;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.12);
  background: var(--surface-3);
  color: var(--text-main);
  font-size: 14px;
  font-weight: 600;
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
  box-shadow: inset 2px 2px 4px rgba(0, 0, 0, 0.35), inset -2px -2px 4px rgba(255, 255, 255, 0.04);
}

.filter-select:focus,
.form-input:focus {
  border-color: rgba(255, 255, 255, 0.32);
  box-shadow: 0 0 0 3px rgba(74, 222, 128, 0.12), inset 2px 2px 4px rgba(0, 0, 0, 0.35), inset -2px -2px 4px rgba(255, 255, 255, 0.04);
}

.filter-select option,
.form-input option {
  background: #223428;
  color: var(--text-main);
}

.table-container,
.inventory-table-container {
  overflow: hidden;
  border-radius: 20px;
  background: var(--surface-2);
  border: 1px solid var(--line-soft);
  box-shadow:
    12px 12px 22px rgba(8, 13, 10, 0.48),
    -10px -10px 20px rgba(43, 62, 47, 0.44),
    inset 1px 1px 0 rgba(255, 255, 255, 0.06),
    inset -1px -1px 0 rgba(0, 0, 0, 0.28);
}

.inventory-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  padding: 18px 20px 0;
  margin-bottom: 0;
}

.standalone-actions {
  padding: 0 0 18px;
}

.bookings-table,
.inventory-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  table-layout: auto;
}

.bookings-table thead,
.inventory-table thead {
  background: rgba(255, 255, 255, 0.04);
}

.bookings-table th,
.inventory-table th {
  padding: 18px 20px;
  text-align: left;
  vertical-align: middle;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  font-size: 11px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.9px;
  color: var(--text-muted);
  white-space: nowrap;
}

.bookings-table td,
.inventory-table td {
  padding: 18px 20px;
  vertical-align: top;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  color: var(--text-main);
  font-size: 14px;
  line-height: 1.45;
}

.bookings-table tbody tr,
.inventory-table tbody tr {
  transition: background 0.2s ease;
}

.bookings-table tbody tr:hover,
.inventory-table tbody tr:hover {
  background: rgba(255, 255, 255, 0.035);
}

.bookings-table th:first-child,
.inventory-table th:first-child,
.bookings-table td:first-child,
.inventory-table td:first-child {
  padding-left: 24px;
}

.bookings-table th:last-child,
.inventory-table th:last-child,
.bookings-table td:last-child,
.inventory-table td:last-child {
  padding-right: 24px;
}

.inventory-table th:nth-child(1),
.inventory-table td:nth-child(1) {
  width: 74px;
}

.inventory-table th:nth-child(5),
.inventory-table td:nth-child(5) {
  min-width: 240px;
}

.inventory-table th:last-child,
.inventory-table td:last-child,
.bookings-table th:last-child,
.bookings-table td:last-child {
  width: 110px;
}

.farmer-info,
.machinery-info {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.farmer-info strong,
.machinery-info strong {
  color: var(--text-main);
}

.farmer-info small,
.machinery-info small {
  color: var(--text-soft);
  font-size: 12px;
}

.price-cell {
  font-weight: 800;
  color: #9af0b5;
  white-space: nowrap;
}

.price-display {
  display: flex;
  flex-direction: column;
  gap: 9px;
  min-width: 0;
}

.price-row {
  display: grid;
  grid-template-columns: minmax(96px, 108px) minmax(0, 1fr);
  align-items: start;
  gap: 10px;
  font-size: 13px;
}

.price-label {
  font-weight: 700;
  color: var(--text-soft);
}

.price-value {
  font-weight: 800;
  color: #9af0b5;
  word-break: break-word;
}

.badge,
.status-badge,
.barangay-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 6px 12px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 700;
  line-height: 1.2;
  white-space: nowrap;
}

.badge-primary { background: rgba(96, 165, 250, 0.18); color: #bfdbfe; border: 1px solid rgba(96, 165, 250, 0.24); }
.badge-warning { background: rgba(251, 191, 36, 0.18); color: #fde68a; border: 1px solid rgba(251, 191, 36, 0.24); }
.badge-info { background: rgba(129, 140, 248, 0.18); color: #c7d2fe; border: 1px solid rgba(129, 140, 248, 0.24); }
.badge-success { background: rgba(74, 222, 128, 0.18); color: #bbf7d0; border: 1px solid rgba(74, 222, 128, 0.24); }

.status-success { background: rgba(74, 222, 128, 0.18); color: #bbf7d0; border: 1px solid rgba(74, 222, 128, 0.24); }
.status-info { background: rgba(96, 165, 250, 0.18); color: #bfdbfe; border: 1px solid rgba(96, 165, 250, 0.24); }
.status-warning { background: rgba(251, 191, 36, 0.18); color: #fde68a; border: 1px solid rgba(251, 191, 36, 0.24); }
.status-danger { background: rgba(248, 113, 113, 0.18); color: #fecaca; border: 1px solid rgba(248, 113, 113, 0.24); }
.status-default { background: rgba(203, 213, 225, 0.14); color: #dbe4ec; border: 1px solid rgba(203, 213, 225, 0.2); }

.barangay-badge {
  justify-content: flex-start;
  background: rgba(96, 165, 250, 0.16);
  color: #bfdbfe;
  border: 1px solid rgba(96, 165, 250, 0.22);
}

.action-buttons,
.actions-cell {
  display: flex;
  align-items: center;
  gap: 8px;
}

.btn-icon-small,
.btn-sm {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 38px;
  height: 38px;
  padding: 0 12px;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.06);
  color: var(--text-main);
  cursor: pointer;
  transition: transform 0.18s ease, background 0.18s ease, border-color 0.18s ease;
}

.btn-icon-small:hover,
.btn-sm:hover {
  transform: translateY(-1px);
  background: rgba(255, 255, 255, 0.12);
  border-color: rgba(255, 255, 255, 0.2);
}

.btn-info {
  background: rgba(96, 165, 250, 0.16);
  border-color: rgba(96, 165, 250, 0.2);
}

.btn-icon-small.btn-danger,
.btn-sm.btn-danger {
  background: rgba(248, 113, 113, 0.14);
  border-color: rgba(248, 113, 113, 0.2);
  color: #fecaca;
}

.btn-icon-small.btn-danger:hover,
.btn-sm.btn-danger:hover {
  background: rgba(248, 113, 113, 0.2);
}

.btn-primary,
.btn-secondary,
.btn-success,
.btn-danger,
.btn-upload-picture,
.btn-remove-picture {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  min-height: 44px;
  padding: 12px 18px;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 800;
  border: 1px solid transparent;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease;
}

.btn-primary {
  background: linear-gradient(135deg, #60a5fa, #2563eb);
  color: white;
  box-shadow: 0 8px 20px rgba(37, 99, 235, 0.28);
}

.btn-success {
  background: linear-gradient(135deg, #4ade80, #16a34a);
  color: #082111;
  box-shadow: 0 8px 20px rgba(22, 163, 74, 0.24);
}

.btn-secondary {
  background: rgba(255, 255, 255, 0.08);
  color: var(--text-main);
  border-color: rgba(255, 255, 255, 0.12);
}

.btn-danger,
.btn-remove-picture {
  background: linear-gradient(135deg, #f87171, #dc2626);
  color: white;
  box-shadow: 0 8px 20px rgba(220, 38, 38, 0.24);
}

.btn-upload-picture {
  width: 100%;
  background: linear-gradient(135deg, #60a5fa, #2563eb);
  color: white;
}

.btn-primary:hover,
.btn-secondary:hover,
.btn-success:hover,
.btn-danger:hover,
.btn-upload-picture:hover,
.btn-remove-picture:hover {
  transform: translateY(-1px);
  filter: brightness(1.04);
}

.btn-primary:disabled,
.btn-secondary:disabled,
.btn-success:disabled,
.btn-danger:disabled {
  opacity: 0.7;
  cursor: not-allowed;
  transform: none;
}

.btn-icon {
  font-size: 16px;
}

.modal-overlay {
  position: fixed;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  background: rgba(7, 12, 9, 0.7);
  backdrop-filter: blur(8px);
  z-index: 1000;
}

.modal-content {
  width: min(90%, 640px);
  max-height: 90vh;
  overflow-y: auto;
  background: var(--surface-1);
  color: var(--text-main);
  border-radius: 22px;
  border: 1px solid var(--line-soft);
  box-shadow: 0 24px 64px rgba(0, 0, 0, 0.4);
}

.modal-large { max-width: 820px; }
.modal-xlarge { max-width: 1080px; }
.modal-small { max-width: 420px; }

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  padding: 24px 26px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.modal-header h2 {
  margin: 0;
  font-size: 24px;
  font-weight: 800;
  color: var(--text-main);
}

.modal-close {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.06);
  color: var(--text-main);
  font-size: 20px;
  cursor: pointer;
}

.modal-body {
  padding: 24px 26px 28px;
}

.form-group {
  margin-bottom: 18px;
}

.form-hint {
  display: block;
  margin-top: 6px;
  font-size: 12px;
  color: var(--text-soft);
}

.form-row {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
}

.booking-details {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.detail-section {
  padding: 18px;
  background: var(--surface-2);
  border: 1px solid var(--line-soft);
  border-radius: 16px;
}

.detail-section h3 {
  margin: 0 0 14px;
  font-size: 18px;
  color: var(--text-main);
}

.details-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px 20px;
}

.detail-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.detail-item label {
  font-size: 12px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.7px;
  color: var(--text-soft);
}

.price-highlight {
  color: #9af0b5;
  font-size: 20px;
}

.notes-text {
  margin: 0;
  padding: 16px;
  background: rgba(255, 255, 255, 0.04);
  border-radius: 12px;
  color: var(--text-muted);
  line-height: 1.7;
}

.loading-cell,
.empty-cell {
  padding: 42px 24px !important;
  text-align: center;
  color: var(--text-muted);
}

.empty-state {
  padding: 26px;
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px dashed rgba(255, 255, 255, 0.12);
  text-align: center;
  color: var(--text-muted);
}

.loading-spinner,
.spinner-small {
  border-radius: 999px;
  animation: spin 1s linear infinite;
}

.loading-spinner {
  width: 40px;
  height: 40px;
  margin: 0 auto 16px;
  border: 3px solid rgba(255, 255, 255, 0.08);
  border-top: 3px solid var(--success);
}

.spinner-small {
  width: 20px;
  height: 20px;
  border: 2px solid rgba(255, 255, 255, 0.1);
  border-top: 2px solid var(--info);
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.alert {
  position: fixed;
  top: 20px;
  right: 20px;
  z-index: 2000;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  min-width: 320px;
  max-width: 420px;
  padding: 16px 18px;
  border-radius: 14px;
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.24);
  backdrop-filter: blur(12px);
}

.alert-error { background: rgba(127, 29, 29, 0.92); color: #fecaca; border-left: 4px solid #ef4444; }
.alert-success { background: rgba(6, 95, 70, 0.92); color: #d1fae5; border-left: 4px solid #10b981; }
.alert-warning { background: rgba(120, 53, 15, 0.92); color: #fde68a; border-left: 4px solid #f59e0b; }

.alert-close {
  background: none;
  border: none;
  color: inherit;
  font-size: 18px;
  cursor: pointer;
  opacity: 0.85;
}

.warning-text {
  color: #fecaca;
  font-size: 14px;
  margin-top: 8px;
}

.barangay-assignment-group {
  padding: 20px;
  margin-bottom: 24px;
  border-radius: 18px;
  background: rgba(251, 191, 36, 0.1);
  border: 1px solid rgba(251, 191, 36, 0.25);
}

.barangay-warning {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 16px;
  padding: 12px 14px;
  border-radius: 12px;
  background: rgba(251, 191, 36, 0.12);
  color: #fde68a;
  border-left: 4px solid #f59e0b;
  font-weight: 700;
}

.warning-icon { font-size: 18px; }

.barangay-label {
  color: #fde68a;
}

.barangay-loading {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 0;
  color: var(--text-muted);
}

.barangay-select-emphasized {
  border-color: rgba(251, 191, 36, 0.35);
}

.barangay-select-emphasized:focus {
  border-color: rgba(251, 191, 36, 0.5);
  box-shadow: 0 0 0 3px rgba(251, 191, 36, 0.12), inset 2px 2px 4px rgba(0, 0, 0, 0.35), inset -2px -2px 4px rgba(255, 255, 255, 0.04);
}

.barangay-selected {
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 12px;
  background: rgba(74, 222, 128, 0.12);
  border-left: 4px solid #22c55e;
  color: #bbf7d0;
  font-weight: 700;
}

.barangay-hint {
  color: rgba(254, 230, 138, 0.86);
}

.barangay-read-only {
  margin-top: 12px;
  padding: 14px;
  border-radius: 12px;
  background: rgba(74, 222, 128, 0.1);
  border: 1px solid rgba(74, 222, 128, 0.2);
  color: #bbf7d0;
}

.barangay-read-only .barangay-info {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
  font-size: 15px;
  font-weight: 700;
}

.barangay-read-only .barangay-info::before {
  content: '✓';
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 22px;
  height: 22px;
  border-radius: 999px;
  background: #22c55e;
  color: #082111;
  font-size: 12px;
  font-weight: 900;
}

.picture-upload-section {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 16px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px dashed rgba(255, 255, 255, 0.16);
  border-radius: 16px;
}

.picture-preview {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding: 14px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 14px;
}

.preview-image {
  width: 100%;
  max-width: 250px;
  min-height: 150px;
  height: auto;
  display: block;
  object-fit: contain;
  object-position: center;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
}

.picture-placeholder {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  text-align: center;
  color: var(--text-soft);
}

.placeholder-icon {
  margin-bottom: 8px;
  font-size: 48px;
}

.picture-placeholder p {
  margin: 0;
  font-size: 14px;
}

.file-input-hidden {
  display: none;
}

@media (max-width: 1100px) {
  .page-header {
    flex-direction: column;
    align-items: stretch;
  }

  .inventory-actions {
    justify-content: flex-start;
  }

  .bookings-table,
  .inventory-table {
    min-width: 920px;
  }

  .table-container,
  .inventory-table-container {
    overflow-x: auto;
  }
}

@media (max-width: 768px) {
  .machinery-management-page {
    padding: 18px;
  }

  .page-header,
  .section {
    padding: 20px;
    border-radius: 20px;
  }

  .page-title {
    font-size: 28px;
  }

  .stats-grid {
    grid-template-columns: 1fr;
  }

  .form-row,
  .details-grid {
    grid-template-columns: 1fr;
  }

  .modal-overlay {
    padding: 14px;
  }

  .modal-header,
  .modal-body {
    padding-left: 18px;
    padding-right: 18px;
  }

  .modal-actions {
    flex-direction: column-reverse;
  }

  .modal-actions > * {
    width: 100%;
  }

  .alert {
    left: 14px;
    right: 14px;
    min-width: auto;
    max-width: none;
  }
}

@media (max-width: 480px) {
  .machinery-management-page {
    padding: 14px;
  }

  .page-header,
  .section {
    padding: 18px;
  }

  .page-title {
    font-size: 24px;
  }

  .bookings-table th,
  .inventory-table th,
  .bookings-table td,
  .inventory-table td {
    padding-top: 16px;
    padding-bottom: 16px;
  }
}

/* Dashboard theme refinement override */
.machinery-management-page::before {
  background:
    radial-gradient(ellipse 80% 50% at 10% 90%, rgba(17, 94, 41, 0.18) 0%, transparent 60%),
    radial-gradient(ellipse 70% 50% at 90% 10%, rgba(45, 212, 191, 0.10) 0%, transparent 60%) !important;
}

.machinery-management-page::after {
  background:
    radial-gradient(circle at 92% 8%, rgba(45, 212, 191, 0.12) 0%, transparent 22%),
    radial-gradient(circle at 8% 88%, rgba(74, 222, 128, 0.12) 0%, transparent 20%),
    radial-gradient(circle at 76% 78%, rgba(163, 230, 53, 0.08) 0%, transparent 18%) !important;
}

.page-header,
.section,
.stat-card,
.filters-section,
.table-card,
.modal-content {
  border-color: rgba(190, 235, 203, 0.14) !important;
}

.btn-primary,
.btn-secondary,
.action-btn,
.filter-select,
.search-input,
.form-input,
.form-select {
  border-color: rgba(190, 235, 203, 0.24) !important;
}
</style>
