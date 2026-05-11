<template>
  <div class="user-management-container">
    <el-card class="box-card" shadow="hover">
      <template #header>
        <div class="card-header">
          <span class="title">用户管理系统</span>
          <el-button type="primary" @click="showAddDialog">
            <el-icon style="margin-right: 5px"><Plus /></el-icon> 新增用户
          </el-button>
        </div>
      </template>

      <!-- Search Section -->
      <div class="search-section">
        <el-input
          v-model="searchId"
          placeholder="请输入用户 ID 进行搜索"
          class="search-input"
          clearable
          @keyup.enter="handleSearch"
        >
          <template #prefix>
            <el-icon><Search /></el-icon>
          </template>
        </el-input>
        <el-button type="primary" @click="handleSearch" :loading="searchLoading">查询</el-button>
        <el-button @click="resetSearch" v-if="isSearchResult">重置</el-button>
      </div>

      <!-- Search Result Alert -->
      <el-alert
        v-if="searchNotFound"
        title="查无此人"
        type="warning"
        description="未找到对应 ID 的用户。"
        show-icon
        :closable="false"
        style="margin-bottom: 20px"
      />

      <!-- User List Table -->
      <el-table
        :data="tableData"
        style="width: 100%; margin-top: 20px"
        v-loading="loading"
        border
        stripe
      >
        <el-table-column prop="id" label="ID" width="80" align="center" />
        <el-table-column prop="username" label="用户名" />
        <el-table-column prop="email" label="邮箱" />
        <el-table-column label="操作" width="180" fixed="right" align="center">
          <template #default="scope">
            <el-button size="small" @click="handleEdit(scope.row)">编辑</el-button>
            <el-button
              size="small"
              type="danger"
              @click="handleDelete(scope.row)"
            >删除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </el-card>

    <!-- Dialog -->
    <el-dialog
      v-model="dialogVisible"
      :title="dialogTitle"
      width="500px"
      :before-close="handleClose"
    >
      <el-form :model="form" :rules="rules" ref="formRef" label-width="80px">
        <el-form-item label="用户名" prop="username">
          <el-input v-model="form.username" placeholder="请输入用户名" />
        </el-form-item>
        <el-form-item label="邮箱" prop="email">
          <el-input v-model="form.email" placeholder="请输入邮箱" />
        </el-form-item>
      </el-form>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="dialogVisible = false">取消</el-button>
          <el-button type="primary" @click="submitForm" :loading="submitLoading">
            确定
          </el-button>
        </span>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import axios from 'axios'
import { ElMessage, ElMessageBox } from 'element-plus'
import { Plus, Search } from '@element-plus/icons-vue'

const tableData = ref([])
const loading = ref(false)
const searchId = ref('')
const searchLoading = ref(false)
const searchResultUser = ref(null)
const searchNotFound = ref(false)
const isSearchResult = ref(false)

const dialogVisible = ref(false)
const dialogTitle = ref('新增用户')
const submitLoading = ref(false)
const startEdit = ref(false)
const formRef = ref(null)

const form = reactive({
  id: null,
  username: '',
  email: ''
})

const rules = {
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' },
    { min: 2, message: '长度至少 2 个字符', trigger: 'blur' },
    { max: 10, message: '长度最多 10 个字符', trigger: 'blur' }
  ],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入正确的邮箱格式', trigger: 'blur' }
  ]
}

const api = axios.create({
  baseURL: '/api/users'
})

// Fetch all users
const fetchUsers = async () => {
  if (isSearchResult.value) return 
  loading.value = true
  try {
    const { data } = await api.get('')
    tableData.value = data
  } catch (error) {
    ElMessage.error('获取用户列表失败')
  } finally {
    loading.value = false
  }
}

// Search by ID
const handleSearch = async () => {
  if (!searchId.value) {
    ElMessage.warning('请输入用户 ID')
    return
  }
  searchLoading.value = true
  searchResultUser.value = null
  searchNotFound.value = false
  
  try {
    const { data } = await api.get(`/${searchId.value}`)
    searchResultUser.value = data
    isSearchResult.value = true
    // 查询成功后，表格只显示查询到的用户
    tableData.value = [data]
  } catch (error) {
    if (error.response && error.response.status === 404) {
      searchNotFound.value = true
      isSearchResult.value = true
      // 查询失败，表格清空
      tableData.value = []
    } else {
      ElMessage.error('查询失败')
    }
  } finally {
    searchLoading.value = false
  }
}

const resetSearch = () => {
  searchId.value = ''
  searchResultUser.value = null
  searchNotFound.value = false
  isSearchResult.value = false
  fetchUsers()
}

// Delete
const handleDelete = (row) => {
  ElMessageBox.confirm(
    `确定要删除用户 "${row.username}" 吗?`,
    '警告',
    {
      confirmButtonText: '删除',
      cancelButtonText: '取消',
      type: 'warning',
    }
  )
    .then(async () => {
      try {
        await api.delete(`/${row.id}`)
        ElMessage.success('删除成功')
        if (isSearchResult.value) {
          tableData.value = tableData.value.filter(u => u.id !== row.id)
          searchResultUser.value = null
        } else {
          fetchUsers()
        }
      } catch (error) {
        ElMessage.error('删除失败')
      }
    })
    .catch(() => {})
}

// Add/Edit
const showAddDialog = () => {
  dialogTitle.value = '新增用户'
  startEdit.value = false
  form.id = null
  form.username = ''
  form.email = ''
  dialogVisible.value = true
}

const handleEdit = (row) => {
  dialogTitle.value = '编辑用户'
  startEdit.value = true
  form.id = row.id
  form.username = row.username
  form.email = row.email
  dialogVisible.value = true
}

const handleClose = (done) => {
  if (formRef.value) formRef.value.resetFields()
  done()
}

const submitForm = async () => {
  if (!formRef.value) return
  await formRef.value.validate(async (valid) => {
    if (valid) {
      submitLoading.value = true
      try {
        if (startEdit.value) {
          const { data } = await api.put(`/${form.id}`, form)
          ElMessage.success('更新成功')
          if (isSearchResult.value) {
            tableData.value = [data]
            searchResultUser.value = data
          } else {
            fetchUsers()
          }
        } else {
          await api.post('', form)
          ElMessage.success('创建成功')
          fetchUsers()
        }
        dialogVisible.value = false
      } catch (error) {
        ElMessage.error('操作失败')
      } finally {
        submitLoading.value = false
      }
    }
  })
}

onMounted(() => {
  fetchUsers()
})
</script>

<style scoped>
.user-management-container {
  max-width: 95%;
  width: 1400px;
  margin: 20px auto;
  padding: 0 20px;
  box-sizing: border-box;
  height: calc(100vh - 40px);
  display: flex;
  flex-direction: column;
}

.box-card {
  border-radius: 20px;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.98) 0%, rgba(249, 250, 252, 0.95) 100%);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.08), 
              0 8px 20px rgba(0, 0, 0, 0.04);
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  transition: box-shadow 0.3s ease;
}

.box-card:hover {
  box-shadow: 0 25px 70px rgba(0, 0, 0, 0.1), 
              0 10px 25px rgba(0, 0, 0, 0.05);
}

:deep(.el-card__body) {
  flex: 1;
  display: flex;
  flex-direction: column;
  padding: 24px;
}

:deep(.el-card__header) {
  padding: 24px;
  border-bottom: 1px solid rgba(228, 231, 237, 0.6);
  background: linear-gradient(to bottom, rgba(255, 255, 255, 0.5), transparent);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
}

.title {
  font-size: 26px;
  font-weight: 700;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: -0.5px;
  position: relative;
  padding-bottom: 4px;
}



.search-section {
  display: flex;
  gap: 12px;
  margin-bottom: 24px;
  align-items: center;
  flex-wrap: wrap;
  padding: 20px;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.04) 0%, rgba(118, 75, 162, 0.04) 100%);
  border-radius: 16px;
  border: 1px solid rgba(102, 126, 234, 0.1);
}

.search-input {
  width: 100%;
  max-width: 360px;
}

:deep(.el-input__wrapper) {
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  transition: all 0.3s ease;
  border: 1px solid #e4e7ed;
}

:deep(.el-input__wrapper:hover) {
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.15);
  border-color: #667eea;
}

:deep(.el-input__wrapper.is-focus) {
  box-shadow: 0 4px 16px rgba(102, 126, 234, 0.25);
  border-color: #667eea;
}

/* Button Styles */
:deep(.el-button) {
  border-radius: 10px;
  font-weight: 500;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  border: none;
  letter-spacing: 0.3px;
}

:deep(.el-button--primary) {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
  padding: 10px 24px;
}

:deep(.el-button--primary:hover) {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
  background: linear-gradient(135deg, #7c8ff0 0%, #8a5bb5 100%);
}

:deep(.el-button--primary:active) {
  transform: translateY(0);
  box-shadow: 0 2px 8px rgba(102, 126, 234, 0.3);
}

:deep(.el-button--default) {
  background: #ffffff;
  border: 1px solid #dcdfe6;
  color: #606266;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
}

:deep(.el-button--default:hover) {
  background: #f5f7fa;
  border-color: #c0c4cc;
  transform: translateY(-1px);
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
}

:deep(.el-button--danger) {
  background: linear-gradient(135deg, #f56c6c 0%, #ff6b9d 100%);
  box-shadow: 0 3px 10px rgba(245, 108, 108, 0.3);
}

:deep(.el-button--danger:hover) {
  background: linear-gradient(135deg, #f78989 0%, #ff85b0 100%);
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(245, 108, 108, 0.4);
}

/* Table Styles */
:deep(.el-table) {
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.04);
  border: 1px solid rgba(228, 231, 237, 0.6);
}

:deep(.el-table th.el-table__cell) {
  background: linear-gradient(to bottom, #f9fafb, #f5f7fa);
  font-weight: 600;
  color: #303133;
  padding: 16px 0;
  border-bottom: 2px solid #e4e7ed;
  font-size: 14px;
  letter-spacing: 0.3px;
}

:deep(.el-table .el-table__cell) {
  padding: 14px 0;
  font-size: 14px;
}

:deep(.el-table tbody tr) {
  transition: all 0.3s ease;
}

:deep(.el-table tbody tr:hover) {
  background: linear-gradient(90deg, rgba(102, 126, 234, 0.04) 0%, rgba(118, 75, 162, 0.02) 100%);
  transform: scale(1.001);
}

:deep(.el-table--striped .el-table__body tr.el-table__row--striped td.el-table__cell) {
  background: rgba(250, 251, 252, 0.5);
}

/* Alert Styles */
:deep(.el-alert) {
  border-radius: 12px;
  border-left-width: 4px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.04);
}

:deep(.el-alert--warning) {
  background: linear-gradient(90deg, rgba(230, 162, 60, 0.08) 0%, rgba(230, 162, 60, 0.04) 100%);
  border-color: #e6a23c;
}

/* Dialog Styles */
:deep(.el-dialog) {
  border-radius: 20px;
  box-shadow: 0 25px 70px rgba(0, 0, 0, 0.15);
  overflow: hidden;
}

:deep(.el-dialog__header) {
  padding: 24px;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.06) 0%, rgba(118, 75, 162, 0.06) 100%);
  border-bottom: 1px solid #e4e7ed;
}

:deep(.el-dialog__title) {
  font-size: 20px;
  font-weight: 600;
  color: #303133;
}

:deep(.el-dialog__body) {
  padding: 24px;
}

:deep(.el-form-item__label) {
  font-weight: 500;
  color: #606266;
}

/* Loading */
:deep(.el-loading-mask) {
  border-radius: 16px;
  backdrop-filter: blur(4px);
}

/* Mobile Responsiveness */
@media (max-width: 768px) {
  .user-management-container {
    margin: 10px auto;
    padding: 0 10px;
    height: calc(100vh - 20px);
  }
  
  .box-card {
    border-radius: 16px;
  }
  
  :deep(.el-card__body) {
    padding: 16px;
  }
  
  :deep(.el-card__header) {
    padding: 16px;
  }
  
  .card-header {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .title {
    font-size: 20px;
  }
  
  .search-section {
    flex-direction: column;
    align-items: stretch;
    padding: 16px;
  }
  
  .search-input {
    max-width: 100%;
  }
  
  .card-header :deep(.el-button),
  .search-section :deep(.el-button) {
    width: 100%;
    margin-left: 0 !important;
    margin-top: 8px;
  }
  
  /* Ensure table buttons are not affected */
  :deep(.el-table .el-button) {
    width: auto;
    margin-top: 0;
  }
}

/* Animations */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.user-management-container {
  animation: fadeIn 0.5s ease-out;
}
</style>
