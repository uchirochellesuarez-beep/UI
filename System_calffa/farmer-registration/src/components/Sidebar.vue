<template>
  <div class="sidebar-wrapper" v-if="!isNonMember">
    <!-- Sidebar Navigation -->
    <nav class="sidebar">
      <div class="backdrop-sidebar backdrop-theme"></div>

    <!-- Navigation Sections with Grouped Items -->
    <div class="nav-sections">
      <!-- FARM MANAGEMENT Section -->
      <div class="nav-section">
        <div class="section-header">
          <span class="section-title">FARM MANAGEMENT</span>
        </div>
        <ul class="nav-list">
          <li
            v-for="item in farmManagementItems"
            :key="item.route"
            :class="{ active: isActiveRoute(item.route) }"
            @click="handleMenuClick(item)"
          >
            <router-link class="nav-link" :to="item.route" :aria-label="item.text">
              <component :is="item.icon" class="icon-component" size="20" color="currentColor"></component>
              <span class="text">{{ item.text }}</span>
            </router-link>
          </li>
        </ul>
      </div>

      <!-- OPERATIONS Section -->
      <div class="nav-section" v-if="!isBarangayManagpi">
        <div class="section-header">
          <span class="section-title">OPERATIONS</span>
        </div>
        <ul class="nav-list">
          <li
            v-for="item in operationsItems"
            :key="item.route"
            :class="{ active: isActiveRoute(item.route) }"
            @click="handleMenuClick(item)"
          >
            <router-link class="nav-link" :to="item.route" :aria-label="item.text">
              <component :is="item.icon" class="icon-component" size="20" color="currentColor"></component>
              <span class="text">{{ item.text }}</span>
              <span 
                v-if="item.badge" 
                class="nav-badge"
              >
                {{ item.badge }}
              </span>
            </router-link>
          </li>
        </ul>
      </div>

      <!-- Community Section (Farmers and eligible officers) -->
      <div class="nav-section" v-if="canCommunity && !isBarangayManagpi">
        <div class="section-header">
          <span class="section-title">COMMUNITY</span>
        </div>
        <ul class="nav-list">
          <li
            v-for="item in communityItems"
            :key="item.route"
            :class="{ active: isActiveRoute(item.route) }"
            @click="handleMenuClick(item)"
          >
            <router-link class="nav-link" :to="item.route" :aria-label="item.text">
              <component :is="item.icon" class="icon-component" size="20" color="currentColor"></component>
              <span class="text">{{ item.text }}</span>
              <span 
                v-if="item.badge" 
                class="nav-badge"
              >
                {{ item.badge }}
              </span>
            </router-link>
          </li>
        </ul>
      </div>

      <!-- Member Management Section (Admin and President only) -->
      <div class="nav-section" v-if="canManageMembers">
        <div class="section-header">
          <span class="section-title">MEMBER MANAGEMENT</span>
        </div>
        <ul class="nav-list">
          <li
            :class="{ active: isActiveRoute('/farmers-table') }"
            @click="handleMenuClick({ text: 'Members', route: '/farmers-table' })"
          >
            <router-link class="nav-link" to="/farmers-table" aria-label="Members">
              <MembersIcon class="icon-component" size="20" color="currentColor"></MembersIcon>
              <span class="text">Members</span>
            </router-link>
          </li>
        </ul>
      </div>

      <!-- Loan Management Section (Treasurer and President only) -->
      <div class="nav-section" v-if="canManageLoans && !isAdmin && !isBarangayManagpi">
        <div class="section-header">
          <span class="section-title">LOAN MANAGEMENT</span>
        </div>
        <ul class="nav-list">
          <li
            :class="{ active: isActiveRoute('/admin-loans') }"
            @click="handleMenuClick({ text: 'Loan Management', route: '/admin-loans' })"
          >
            <router-link class="nav-link" to="/admin-loans" aria-label="Loan Management">
              <MoneyIcon class="icon-component" size="20" color="currentColor"></MoneyIcon>
              <span class="text">Loan Management</span>
            </router-link>
          </li>
        </ul>
      </div>

      <!-- Machinery Management Section (President only) -->
      <div class="nav-section" v-if="isPresident && !isAdmin && !isBarangayManagpi">
        <div class="section-header">
          <span class="section-title">MACHINERY MANAGEMENT</span>
        </div>
        <ul class="nav-list">
          <li
            :class="{ active: isActiveRoute('/machinery-management') }"
            @click="handleMenuClick({ text: 'Machinery Management System', route: '/machinery-management' })"
          >
            <router-link class="nav-link" to="/machinery-management" aria-label="Machinery Management System">
              <MachineryIcon class="icon-component" size="20" color="currentColor"></MachineryIcon>
              <span class="text">Machinery Management System</span>
            </router-link>
          </li>
        </ul>
      </div>

      <!-- Farmer Income Section (President, Officers, Agriculturist) -->
      <div class="nav-section" v-if="canAccessFarmerIncomeHub && !isAdmin && !isBarangayManagpi">
        <div class="section-header">
          <span class="section-title">KITA NG MAGSASAKA</span>
        </div>
        <ul class="nav-list">
          <li
            :class="{ active: isActiveRoute('/farmer-income-hub') }"
            @click="handleMenuClick({ text: 'Farmer Income Records', route: '/farmer-income-hub' })"
          >
            <router-link class="nav-link" to="/farmer-income-hub" aria-label="Farmer Income Records">
              <DocumentIcon class="icon-component" size="20" color="currentColor"></DocumentIcon>
              <span class="text">Farmer Income Records</span>
            </router-link>
          </li>
        </ul>
      </div>

      <!-- Members Summary (Agriculturist) -->
      <div class="nav-section" v-if="canViewMembersSummary && !isBarangayManagpi">
        <div class="section-header">
          <span class="section-title">MEMBERS</span>
        </div>
        <ul class="nav-list">
          <li
            :class="{ active: isActiveRoute('/members-summary') }"
            @click="handleMenuClick({ text: 'Members Summary', route: '/members-summary' })"
          >
            <router-link class="nav-link" to="/members-summary" aria-label="Members Summary">
              <MembersIcon class="icon-component" size="20" color="currentColor"></MembersIcon>
              <span class="text">Members Summary</span>
            </router-link>
          </li>
        </ul>
      </div>

      <!-- Insights Section -->
      <div class="nav-section">
        <div class="section-header">
          <span class="section-title">INSIGHTS</span>
        </div>
        <ul class="nav-list">
          <li
            v-for="item in insightsItems"
            :key="item.route"
            :class="{ active: isActiveRoute(item.route) }"
            @click="handleMenuClick(item)"
          >
            <router-link class="nav-link" :to="item.route" :aria-label="item.text">
              <component :is="item.icon" class="icon-component" size="20" color="currentColor"></component>
              <span class="text">{{ item.text }}</span>
            </router-link>
          </li>
        </ul>
      </div>

      <!-- Admin Section (if admin) -->
      <div class="nav-section" v-if="isAdmin">
        <div class="section-header">
          <span class="section-title">ADMIN</span>
        </div>
        <ul class="nav-list">
          <li
            v-for="item in adminItems"
            :key="item.route"
            :class="{ active: isActiveRoute(item.route) }"
            @click="handleMenuClick(item)"
          >
            <router-link class="nav-link" :to="item.route" :aria-label="item.text">
              <component :is="item.icon" class="icon-component" size="20" color="currentColor"></component>
              <span class="text">{{ item.text }}</span>
            </router-link>
          </li>
        </ul>
      </div>
    </div>

  </nav>
  </div>
</template>

<script setup>
import { computed, ref } from "vue";
import { useRoute } from "vue-router";
import { useAuthStore } from "../stores/authStore";
import DashboardIcon from "./icons/DashboardIcon.vue";
import MachineryIcon from "./icons/MachineryIcon.vue";
import MoneyIcon from "./icons/MoneyIcon.vue";
import MembersIcon from "./icons/MembersIcon.vue";
import DocumentIcon from "./icons/DocumentIcon.vue";
import ApprovalIcon from "./icons/ApprovalIcon.vue";
import BankIcon from "./icons/BankIcon.vue";
import NewsIcon from "./icons/NewsIcon.vue";
import AnnouncementIcon from "./icons/AnnouncementIcon.vue";
import FarmIcon from "./icons/FarmIcon.vue";
import SettingsIcon from "./icons/SettingsIcon.vue";
import AnalyticsIcon from "./icons/AnalyticsIcon.vue";

const emit = defineEmits(['menu-click', 'active-menu', 'toggle']);

const route = useRoute();
const authStore = useAuthStore();
const isCollapsed = ref(false);

const currentUser = computed(() => authStore.currentUser);
const isAdmin = computed(() => currentUser.value?.role === 'admin');
const isPresident = computed(() => currentUser.value?.role === 'president');
const isOperator = computed(() => currentUser.value?.role === 'operator');
const isFarmer = computed(() => currentUser.value?.role === 'farmer');
const isOfficer = computed(() => {
  const role = currentUser.value?.role;
  return ['president', 'treasurer', 'auditor', 'agriculturist'].includes(role);
});
const canManageApprovals = computed(() => {
  const role = currentUser.value?.role;
  return ['operator', 'operation_manager', 'business_manager'].includes(role);
});
const canManageFinancial = computed(() => {
  const role = currentUser.value?.role;
  return ['admin', 'president', 'treasurer'].includes(role);
});
const canViewBlockchainAudit = computed(() => {
  const role = currentUser.value?.role;
  return ['admin', 'president', 'treasurer', 'auditor'].includes(role);
});
const canManageMembers = computed(() => {
  // Admin and President can manage members
  const role = currentUser.value?.role;
  return ['admin', 'president'].includes(role);
});

const canViewMembersSummary = computed(() => {
  // Agriculturist can view barangay-scoped member summaries
  const role = currentUser.value?.role;
  return role === 'agriculturist';
});
const canManageLoans = computed(() => {
  // Admin, Treasurer, and President can manage loans
  const role = currentUser.value?.role;
  return ['admin', 'treasurer', 'president'].includes(role);
});
const canAccessFarmerIncome = computed(() => {
  // All officers (President, Treasurer, Auditor) can view eligible farmer income records
  // Agriculturist and Admin excluded
  const role = currentUser.value?.role;
  return ['president', 'treasurer', 'auditor'].includes(role);
});
const canVerifyFarmerIncome = computed(() => {
  // Only President can verify submitted income records
  const role = currentUser.value?.role;
  return role === 'president';
});
const canReviewFarmerIncome = computed(() => {
  // Only Agriculturist can review and manage distribution for eligible records
  const role = currentUser.value?.role;
  return role === 'agriculturist';
});

const canAccessFarmerIncomeHub = computed(() => {
  // President, Officers, and Agriculturist can access the farmer income hub
  const role = currentUser.value?.role;
  return ['president', 'treasurer', 'auditor', 'agriculturist'].includes(role);
});

const canCommunity = computed(() => {
  // Farmers and officers (except agriculturist) can see community section for loans
  const role = currentUser.value?.role;
  return ['farmer', 'treasurer', 'president', 'operation_manager', 'business_manager', 'operator'].includes(role);
});

// Check if user is from Managpi barangay (id = 2) - transactions not available
const isBarangayManagpi = computed(() => {
  return currentUser.value?.barangay_id === 2;
});

// Check if user is a non-member - non-members don't have sidebar access
const isNonMember = computed(() => {
  return currentUser.value?.membership_status === 'non-member';
});

// Handle menu item click
const handleMenuClick = (item) => {
  emit('menu-click', { route: item.route, item });
  emit('active-menu', { activeRoute: item.route, item });
};

// Navigation items organized by category
const farmManagementItems = [
  { text: "Dashboard", route: "/dashboard", icon: DashboardIcon },
];

const operationsItems = computed(() => {
  const items = [];
  const role = currentUser.value?.role;
  
  // Machinery Booking for farmers only (and admins can see all)
  if (!isAdmin.value && currentUser.value?.role === 'farmer') {
    items.push({ text: "Machinery Booking", route: "/machinery-booking", icon: MachineryIcon });
  }
  
  // Machinery Approval for operators, operation managers, business managers, and admins
  if (canManageApprovals.value && !isAdmin.value) {
    items.push({ text: "Machinery Approval", route: "/machinery-approval", icon: ApprovalIcon });
  }

  // Machinery Financial Management for admin, president, and treasurer
  if (canManageFinancial.value) {
    items.push({ text: "Machinery Financial", route: "/machinery-financial", icon: MoneyIcon });
  }

  if (canViewBlockchainAudit.value) {
    items.push({ text: 'Blockchain Verification', route: '/blockchain-verification', icon: DocumentIcon });
  }

  // Share Capital (Savings) for farmer + financial officers
  if (['admin', 'farmer', 'treasurer', 'president'].includes(role)) {
    items.push({ text: 'Share Capital', route: '/share-capital', icon: BankIcon });
  }
  
  return items;
});

const communityItems = computed(() => {
  const role = currentUser.value?.role;
  const items = [];
  
  // Loans - different route for officers vs farmers
  if (role === 'farmer') {
    items.push({ text: "Loans", route: "/loan", icon: MoneyIcon });
  } else if (['treasurer', 'president', 'operation_manager', 'business_manager', 'operator'].includes(role)) {
    items.push({ text: "Loans", route: "/officer-loans", icon: MoneyIcon });
  }
  
  // Kita sa Pagsasaka - for farmers and officers (except admin/agriculturist)
  if (role === 'farmer') {
    items.push({ text: "Kita sa Pagsasaka", route: "/farmer-income", icon: FarmIcon });
  } else if (['president', 'treasurer', 'auditor'].includes(role)) {
    items.push({ text: "Kita sa Pagsasaka", route: "/farmer-income", icon: FarmIcon });
  }
  
  return items;
});

const insightsItems = [
  { text: "News", route: "/news", icon: NewsIcon, badge: null },
  { text: "Announcements", route: "/announcement", icon: AnnouncementIcon, badge: 1 },
];

const adminItems = [
  // { text: "Barangays", route: "/barangays", icon: BankIcon, badge: null },  // REMOVED - Barangays are now fixed
  { text: "Loan Management", route: "/admin-loans", icon: MoneyIcon, badge: null },
  { text: "Loan AI Assessment", route: "/loan-ai-assessment", icon: MoneyIcon, badge: null },
  { text: "Machinery Management", route: "/machinery-management", icon: MachineryIcon, badge: null },
  { text: "System Activity", route: "/system-activity", icon: DocumentIcon, badge: null },
  { text: "Financial Overview", route: "/financial-overview", icon: MoneyIcon, badge: null },
];

const isActiveRoute = (path) => {
  return route.path === path || route.path.startsWith(path + '/');
};

</script>

<style scoped>
/* Sidebar Wrapper */
.sidebar-wrapper {
  position: relative;
  height: 100%;
}

.sidebar {
  position: fixed;
  top: 70px;
  left: 0;
  width: 260px;
  height: calc(100vh - 70px);
  background: linear-gradient(170deg, #132119 0%, #182a20 38%, #1f3328 70%, #244033 100%);
  color: white;
  padding: 0;
  display: flex;
  flex-direction: column;
  box-shadow:
    14px 0 24px rgba(8, 12, 10, 0.56),
    inset -1px 0 0 rgba(255, 255, 255, 0.06),
    inset 1px 0 0 rgba(0, 0, 0, 0.35);
  border-right: 1px solid rgba(127, 161, 140, 0.28);
  z-index: 999;
  overflow-y: auto;
  overflow-x: hidden;
  transition: width 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  /* Ensure sidebar stays fixed and doesn't resize */
  will-change: width;
  backface-visibility: hidden;
  transform: translateZ(0);
  /* Prevent sidebar from moving during scroll */
  position: fixed !important;
}

.sidebar .backdrop-sidebar {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 0;
  pointer-events: none;
  opacity: 0.3;
  mix-blend-mode: multiply;
}

.sidebar::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image:
    radial-gradient(circle at 20% 12%, rgba(107, 191, 89, 0.08) 0%, transparent 32%),
    radial-gradient(circle at 85% 88%, rgba(250, 204, 21, 0.07) 0%, transparent 35%),
    repeating-linear-gradient(
      145deg,
      transparent,
      transparent 34px,
      rgba(255, 255, 255, 0.02) 34px,
      rgba(255, 255, 255, 0.02) 68px
    );
  pointer-events: none;
  opacity: 0.55;
}

.sidebar-header {
  padding: 24px 20px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
  position: relative;
  background: rgba(0, 0, 0, 0.15);
  margin-bottom: 8px;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.calffa-logo-container {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
  min-width: 0;
}

.toggle-btn {
  width: 36px;
  height: 36px;
  background: rgba(255, 255, 255, 0.15);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 8px;
  color: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  flex-shrink: 0;
  font-size: 20px;
}

.toggle-btn:hover {
  background: rgba(255, 255, 255, 0.25);
  transform: scale(1.1);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.toggle-btn:active {
  transform: scale(0.95);
}

.toggle-icon {
  font-weight: 700;
  transition: transform 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.toggle-icon.rotated {
  transform: rotate(180deg);
}

.sidebar.collapsed {
  width: 80px;
}

.sidebar.collapsed .calffa-text {
  display: none;
}

.sidebar.collapsed .calffa-logo-container {
  justify-content: center;
}

.sidebar.collapsed .section-header {
  display: none;
}

.sidebar.collapsed .text,
.sidebar.collapsed .nav-badge,
.sidebar.collapsed .section-header,
.sidebar.collapsed .version-text {
  display: none;
}

.sidebar.collapsed .nav-link {
  justify-content: center;
  padding: 12px;
  gap: 0;
}

.sidebar.collapsed .icon {
  font-size: 24px;
}

.sidebar.collapsed .icon-component {
  width: 24px;
  height: 24px;
  padding: 3px;
}

.rice-logo {
  font-size: 32px;
  width: 56px;
  height: 56px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 14px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  flex-shrink: 0;
  animation: sway 3s ease-in-out infinite;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

@keyframes sway {
  0%, 100% { transform: rotate(-2deg); }
  50% { transform: rotate(2deg); }
}

.calffa-brand {
  font-size: 20px;
  font-weight: 800;
  letter-spacing: 1px;
  color: white;
  line-height: 1.2;
}

.calffa-tagline {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.8);
  font-weight: 500;
  line-height: 1.2;
}

/* Navigation Sections */
.nav-sections {
  flex: 1;
  overflow-y: auto;
  padding: 18px 0 22px;
  position: relative;
  z-index: 1;
}

.nav-section {
  margin-bottom: 28px;
}

.nav-section:last-child {
  margin-bottom: 16px;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 12px;
  padding: 8px 14px;
  margin: 0 12px 10px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1.05px;
  color: rgba(211, 233, 219, 0.86);
  border: 1px solid rgba(127, 161, 140, 0.24);
  border-radius: 10px;
  background: linear-gradient(145deg, rgba(31, 48, 38, 0.78), rgba(21, 34, 27, 0.78));
  box-shadow: inset 1px 1px 0 rgba(178, 208, 189, 0.08), inset -1px -1px 0 rgba(0, 0, 0, 0.3);
}

.section-icon {
  display: none;
}

.section-icon-component {
  display: none;
}

.section-title {
  flex: 1;
}

.nav-list {
  list-style: none;
  margin: 0;
  padding: 0 12px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.nav-link {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 11px 13px;
  color: rgba(231, 245, 236, 0.94);
  text-decoration: none;
  border-radius: 12px;
  font-weight: 600;
  transition: all 0.25s ease;
  font-size: 14px;
  position: relative;
  border: 1px solid rgba(118, 152, 132, 0.2);
  margin-bottom: 0;
  min-height: 48px;
  cursor: pointer;
  user-select: none;
  background: linear-gradient(145deg, rgba(30, 46, 37, 0.88), rgba(23, 36, 29, 0.86));
  box-shadow:
    8px 8px 14px rgba(8, 12, 10, 0.45),
    -6px -6px 12px rgba(41, 60, 48, 0.32),
    inset 1px 1px 0 rgba(171, 201, 184, 0.1);
}

.nav-link:hover {
  background: linear-gradient(145deg, rgba(36, 57, 45, 0.95), rgba(26, 42, 33, 0.95));
  color: #f7fff8;
  transform: translateX(4px);
  border-color: rgba(143, 190, 162, 0.42);
  box-shadow:
    10px 10px 16px rgba(7, 11, 9, 0.5),
    -8px -8px 14px rgba(48, 70, 56, 0.38),
    inset 1px 1px 0 rgba(196, 222, 208, 0.14);
}

.nav-link:active {
  background: rgba(38, 68, 52, 0.9);
  transform: translateX(2px);
}

.nav-link:focus {
  outline: 2px solid rgba(134, 239, 172, 0.52);
  outline-offset: 2px;
  background: rgba(35, 66, 49, 0.82);
}

/* Active state with soft green background and leaf accent */
.active .nav-link {
  color: #fafff5;
  border-color: rgba(163, 230, 173, 0.6);
  font-weight: 700;
  background: linear-gradient(145deg, rgba(31, 80, 57, 0.94), rgba(26, 61, 46, 0.92));
  box-shadow:
    10px 10px 16px rgba(7, 11, 9, 0.5),
    -8px -8px 14px rgba(50, 74, 58, 0.4),
    inset 0 0 0 1px rgba(197, 248, 208, 0.18),
    inset 0 0 18px rgba(110, 231, 183, 0.16);
}

.active .nav-link::before {
  content: '';
  position: absolute;
  left: 0;
  top: 8px;
  bottom: 8px;
  width: 4px;
  border-radius: 999px;
  background: linear-gradient(180deg, #facc15 0%, #86efac 100%);
}

.leaf-accent {
  display: none;
}

.icon {
  font-size: 20px;
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: transform 0.25s ease;
  border-radius: 6px;
}

.icon-component {
  font-size: 20px;
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: transform 0.25s ease;
  border-radius: 8px;
  padding: 4px;
  background: rgba(20, 34, 27, 0.58);
  border: 1px solid rgba(140, 179, 156, 0.2);
}

.nav-link:hover .icon {
  transform: scale(1.1);
  background: rgba(255, 255, 255, 0.1);
}

.nav-link:hover .icon-component {
  transform: scale(1.1);
  background: rgba(61, 106, 80, 0.34);
}

.nav-link:active .icon {
  transform: scale(0.95);
}

.nav-link:active .icon-component {
  transform: scale(0.95);
}

.text {
  flex: 1;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  transition: color 0.25s ease;
}

.nav-badge {
  background: linear-gradient(135deg, #facc15 0%, #f59e0b 100%);
  color: white;
  font-size: 11px;
  font-weight: 700;
  padding: 2px 8px;
  border-radius: 12px;
  min-width: 20px;
  text-align: center;
  box-shadow: 0 4px 10px rgba(245, 158, 11, 0.35);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.7; }
}

.sidebar-footer {
  padding: 20px;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
  margin-top: auto;
  background: rgba(0, 0, 0, 0.15);
  text-align: center;
  position: relative;
  z-index: 1;
}

.farmer-mode {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.8);
  font-weight: 600;
  margin-bottom: 4px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.version-text {
  font-size: 10px;
  color: rgba(255, 255, 255, 0.5);
  font-family: 'Courier New', monospace;
}

/* Scrollbar Styling */
.sidebar::-webkit-scrollbar {
  width: 6px;
}

.sidebar::-webkit-scrollbar-track {
  background: rgba(9, 13, 11, 0.35);
}

.sidebar::-webkit-scrollbar-thumb {
  background: linear-gradient(180deg, rgba(74, 222, 128, 0.45), rgba(250, 204, 21, 0.4));
  border-radius: 3px;
}

.sidebar::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(180deg, rgba(110, 231, 183, 0.6), rgba(252, 211, 77, 0.58));
}

/* Ensure sidebar width never changes */
.sidebar {
  min-width: 0;
  max-width: none;
  /* Prevent any width changes */
  flex-shrink: 0;
  flex-grow: 0;
}

/* MOBILE RESPONSIVENESS */
/* Small Mobile (≤ 480px) */
@media (max-width: 480px) {
  .sidebar {
    width: 192px;
    top: 60px;
    height: calc(100vh - 60px);
  }

  .sidebar.collapsed {
    width: 66px;
  }

  .sidebar-header {
    padding: 12px 12px;
    margin-bottom: 4px;
  }

  .sidebar.collapsed .sidebar-header {
    padding: 12px 6px;
  }

  .calffa-logo-container {
    gap: 8px;
  }

  .sidebar.collapsed .calffa-logo-container {
    gap: 4px;
  }

  .toggle-btn {
    width: 30px;
    height: 30px;
    font-size: 16px;
  }

  .sidebar.collapsed .toggle-btn {
    width: 28px;
    height: 28px;
    font-size: 14px;
  }

  .toggle-icon {
    font-size: 14px;
  }

  .rice-logo {
    width: 40px;
    height: 40px;
    font-size: 20px;
    border-radius: 8px;
  }

  .calffa-brand {
    font-size: 14px;
    letter-spacing: 0.5px;
  }

  .calffa-tagline {
    font-size: 8px;
  }

  .nav-sections {
    padding: 10px 0 12px;
  }

  .nav-section {
    margin-bottom: 16px;
  }

  .section-header {
    padding: 7px 10px;
    margin: 0 8px 6px;
    font-size: 11px;
    gap: 6px;
    letter-spacing: 0.8px;
  }

  .section-icon {
    display: none;
  }

  .nav-list {
    padding: 0 6px;
    gap: 5px;
  }

  .nav-link {
    padding: 7px 8px;
    font-size: 12px;
    gap: 7px;
    min-height: 38px;
    border-radius: 6px;
  }

  .icon,
  .icon-component {
    font-size: 16px;
    width: 22px;
    height: 22px;
    padding: 2px;
  }

  .text {
    font-size: 10.5px;
  }

  .nav-badge {
    font-size: 8px;
    padding: 1px 4px;
    min-width: 14px;
  }

  .sidebar-footer {
    padding: 12px;
  }

  .farmer-mode {
    font-size: 10px;
    margin-bottom: 2px;
  }

  .version-text {
    font-size: 8px;
  }

  .sidebar::-webkit-scrollbar {
    width: 4px;
  }
}

/* Mobile (481px - 768px) */
@media (min-width: 481px) and (max-width: 768px) {
  .sidebar {
    width: 210px;
    top: 65px;
    height: calc(100vh - 65px);
  }

  .sidebar.collapsed {
    width: 70px;
  }

  .sidebar-header {
    padding: 16px 14px;
    margin-bottom: 6px;
  }

  .sidebar.collapsed .sidebar-header {
    padding: 16px 8px;
  }

  .calffa-logo-container {
    gap: 10px;
  }

  .sidebar.collapsed .calffa-logo-container {
    gap: 4px;
  }

  .toggle-btn {
    width: 32px;
    height: 32px;
    font-size: 18px;
  }

  .sidebar.collapsed .toggle-btn {
    width: 30px;
    height: 30px;
    font-size: 16px;
  }

  .rice-logo {
    width: 44px;
    height: 44px;
    font-size: 24px;
    border-radius: 10px;
  }

  .calffa-brand {
    font-size: 16px;
  }

  .calffa-tagline {
    font-size: 9px;
  }

  .nav-sections {
    padding: 14px 0 16px;
  }

  .nav-section {
    margin-bottom: 22px;
  }

  .section-header {
    padding: 8px 12px;
    margin: 0 10px 7px;
    font-size: 11.5px;
    gap: 8px;
    letter-spacing: 0.9px;
  }

  .nav-list {
    padding: 0 7px;
    gap: 5px;
  }

  .nav-link {
    padding: 8px 9px;
    font-size: 12px;
    gap: 9px;
    min-height: 40px;
    border-radius: 8px;
  }

  .icon,
  .icon-component {
    font-size: 17px;
    width: 24px;
    height: 24px;
    padding: 3px;
  }

  .text {
    font-size: 11px;
  }

  .nav-badge {
    font-size: 10px;
    padding: 1px 5px;
    min-width: 18px;
  }

  .sidebar-footer {
    padding: 16px;
  }

  .farmer-mode {
    font-size: 11px;
    margin-bottom: 3px;
  }

  .version-text {
    font-size: 9px;
  }

  .sidebar::-webkit-scrollbar {
    width: 5px;
  }
}

/* Tablet (769px - 1024px) */
@media (min-width: 769px) and (max-width: 1024px) {
  .sidebar {
    width: 240px;
    top: 70px;
    height: calc(100vh - 70px);
  }

  .sidebar.collapsed {
    width: 80px;
  }

  .sidebar-header {
    padding: 20px 18px;
    margin-bottom: 8px;
  }

  .sidebar.collapsed .sidebar-header {
    padding: 20px 10px;
  }

  .calffa-logo-container {
    gap: 12px;
  }

  .sidebar.collapsed .calffa-logo-container {
    gap: 4px;
  }

  .toggle-btn {
    width: 34px;
    height: 34px;
    font-size: 19px;
  }

  .sidebar.collapsed .toggle-btn {
    width: 32px;
    height: 32px;
    font-size: 18px;
  }

  .rice-logo {
    width: 50px;
    height: 50px;
    font-size: 28px;
  }

  .calffa-brand {
    font-size: 18px;
  }

  .calffa-tagline {
    font-size: 10px;
  }

  .nav-sections {
    padding: 18px 0;
  }

  .nav-section {
    margin-bottom: 32px;
  }

  .section-header {
    padding: 11px 18px;
    margin-bottom: 10px;
    font-size: 13px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.15);
  }

  .nav-list {
    padding: 0 10px;
    gap: 6px;
  }

  .nav-link {
    padding: 11px 12px;
    font-size: 13px;
    gap: 11px;
    min-height: 46px;
    border-radius: 9px;
  }

  .icon {
    font-size: 19px;
    width: 27px;
    height: 27px;
  }

  .text {
    font-size: 13px;
  }

  .nav-badge {
    font-size: 10px;
    padding: 2px 6px;
    min-width: 19px;
  }

  .sidebar-footer {
    padding: 18px;
  }

  .farmer-mode {
    font-size: 11px;
    margin-bottom: 3px;
  }

  .version-text {
    font-size: 9px;
  }

  .sidebar::-webkit-scrollbar {
    width: 5px;
  }
}

/* Desktop (1025px+) */
@media (min-width: 1025px) {
  .sidebar {
    width: 260px;
    top: 70px;
    height: calc(100vh - 70px);
  }

  .sidebar.collapsed {
    width: 80px;
  }

  .sidebar-header {
    padding: 24px 20px;
  }

  .sidebar.collapsed .sidebar-header {
    padding: 24px 12px;
  }

  .calffa-logo-container {
    gap: 14px;
  }

  .sidebar.collapsed .calffa-logo-container {
    gap: 4px;
  }

  .toggle-btn {
    display: none;
  }

  .sidebar.collapsed .toggle-btn {
    display: none;
  }

  .nav-sections {
    padding: 20px 0;
  }

  .nav-link {
    min-height: 48px;
  }

  .sidebar::-webkit-scrollbar {
    width: 6px;
  }
}

/* Landscape Orientation - Reduce Height */
@media (max-height: 600px) {
  .sidebar-header {
    padding: 12px 16px;
    margin-bottom: 4px;
  }

  .rice-logo {
    width: 36px;
    height: 36px;
    font-size: 20px;
  }

  .calffa-brand {
    font-size: 14px;
  }

  .calffa-tagline {
    font-size: 8px;
  }

  .nav-sections {
    padding: 12px 0;
  }

  .nav-section {
    margin-bottom: 14px;
  }

  .section-header {
    padding: 8px 16px;
    margin-bottom: 4px;
    font-size: 12px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.15);
  }

  .nav-link {
    padding: 8px 10px;
    font-size: 12px;
    min-height: 36px;
  }

  .icon {
    font-size: 16px;
    width: 20px;
    height: 20px;
  }

  .sidebar-footer {
    padding: 12px;
  }

  .farmer-mode {
    font-size: 10px;
    margin-bottom: 2px;
  }

  .version-text {
    font-size: 8px;
  }
}
</style>
