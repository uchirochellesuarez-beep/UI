<template>
  <div class="blockchain-audit-page">
    <div class="page-header">
      <h1>Blockchain Verification / Audit Trail</h1>
      <p>Internal blockchain integrity check for Module 7 financial records.</p>
    </div>

    <div v-if="!hasAccess" class="access-denied">
      <h2>Access Denied</h2>
      <p>Only Admin, President, Treasurer, and Auditor can view blockchain verification.</p>
    </div>

    <div v-else>
      <div class="actions-bar">
        <button class="btn-primary" @click="loadAuditTrail" :disabled="loading">
          {{ loading ? 'Verifying...' : 'Recalculate and Verify Blocks' }}
        </button>
      </div>

      <div class="summary-grid" v-if="summary">
        <div class="summary-card">
          <span class="label">Total Blocks</span>
          <span class="value">{{ summary.total_blocks }}</span>
        </div>
        <div class="summary-card valid">
          <span class="label">Valid Blocks</span>
          <span class="value">{{ summary.valid_blocks }}</span>
        </div>
        <div class="summary-card tampered">
          <span class="label">Tampered Blocks</span>
          <span class="value">{{ summary.tampered_blocks }}</span>
        </div>
        <div class="summary-card" :class="summary.chain_valid ? 'valid' : 'tampered'">
          <span class="label">Chain Status</span>
          <span class="value">{{ summary.chain_valid ? 'VALID' : 'TAMPERED' }}</span>
        </div>
      </div>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Block ID</th>
              <th>Timestamp</th>
              <th>Type</th>
              <th>Stored Hash</th>
              <th>Recomputed Hash</th>
              <th>Status</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in verification" :key="item.block_id">
              <td>{{ item.block_id }}</td>
              <td>{{ formatDate(item.timestamp) }}</td>
              <td>{{ item.transaction_type }}</td>
              <td class="mono">{{ item.stored_hash }}</td>
              <td class="mono">{{ item.recomputed_hash }}</td>
              <td>
                <span :class="item.is_valid ? 'badge-valid' : 'badge-tampered'">
                  {{ item.is_valid ? 'Valid Block' : 'Tampered Block' }}
                </span>
              </td>
            </tr>
            <tr v-if="verification.length === 0">
              <td colspan="6" class="empty">No blockchain blocks found.</td>
            </tr>
          </tbody>
        </table>
      </div>

      <div v-if="errorMessage" class="error-box">{{ errorMessage }}</div>
    </div>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue';
import { useRouter } from 'vue-router';
import { useAuthStore } from '../stores/authStore';

const API_BASE_URL = 'http://localhost:3000/api';

const authStore = useAuthStore();
const router = useRouter();

const loading = ref(false);
const summary = ref(null);
const verification = ref([]);
const errorMessage = ref('');

const hasAccess = computed(() => {
  const role = authStore.currentUser?.role;
  return ['admin', 'president', 'treasurer', 'auditor'].includes(role);
});

const formatDate = (value) => {
  if (!value) return '-';
  return new Date(value).toLocaleString('en-PH');
};

const loadAuditTrail = async () => {
  if (!authStore.currentUser?.id) return;

  loading.value = true;
  errorMessage.value = '';

  try {
    const query = new URLSearchParams({
      user_id: authStore.currentUser.id,
      limit: '500'
    });

    const response = await fetch(`${API_BASE_URL}/blockchain/audit-trail?${query.toString()}`);
    const data = await response.json();

    if (!response.ok || !data.success) {
      throw new Error(data.message || 'Failed to verify blockchain.');
    }

    summary.value = data.summary;
    verification.value = data.verification || [];
  } catch (error) {
    errorMessage.value = error.message || 'Failed to load blockchain audit trail.';
  } finally {
    loading.value = false;
  }
};

onMounted(async () => {
  if (!hasAccess.value) {
    router.push('/dashboard');
    return;
  }

  await loadAuditTrail();
});
</script>

<style scoped>
.blockchain-audit-page {
  padding: 20px;
}

.page-header h1 {
  margin: 0;
}

.page-header p {
  color: #666;
  margin-top: 8px;
}

.actions-bar {
  margin: 18px 0;
}

.btn-primary {
  background: #0f766e;
  color: #fff;
  border: none;
  padding: 10px 16px;
  border-radius: 8px;
  cursor: pointer;
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.summary-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 12px;
  margin-bottom: 18px;
}

.summary-card {
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
  padding: 12px;
}

.summary-card.valid {
  border-color: #16a34a;
}

.summary-card.tampered {
  border-color: #dc2626;
}

.label {
  display: block;
  color: #666;
  font-size: 13px;
}

.value {
  display: block;
  font-weight: 700;
  margin-top: 4px;
}

.table-wrap {
  overflow: auto;
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 10px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  padding: 10px;
  border-bottom: 1px solid #f1f5f9;
  text-align: left;
  font-size: 13px;
}

.mono {
  font-family: Consolas, 'Courier New', monospace;
  font-size: 11px;
}

.badge-valid {
  background: #dcfce7;
  color: #166534;
  padding: 4px 8px;
  border-radius: 999px;
  font-size: 12px;
}

.badge-tampered {
  background: #fee2e2;
  color: #991b1b;
  padding: 4px 8px;
  border-radius: 999px;
  font-size: 12px;
}

.empty {
  text-align: center;
  color: #64748b;
}

.error-box {
  margin-top: 12px;
  color: #b91c1c;
  background: #fee2e2;
  border: 1px solid #fecaca;
  border-radius: 8px;
  padding: 10px;
}

.access-denied {
  background: #fff;
  border: 1px solid #fca5a5;
  border-radius: 10px;
  padding: 16px;
}
</style>
