<template>
  <div class="container">
    <el-page-header :content="通讯录" />

    <!-- 新增联系人表单 -->
    <el-card class="form-card" shadow="always">
      <el-form :model="newContact" label-width="80px" class="add-form":rules="formRules"  ref="addFormRef">
        <el-row :gutter="20">
          <el-col :span="8">
            <el-form-item label="姓名" prop="name" :rules="[{ required: true, message: '请输入姓名' }]">
              <el-input v-model="newContact.name" placeholder="请输入姓名" clearable />
            </el-form-item>
          </el-col>
          <el-col :span="8">
            <el-form-item label="电话" prop="phone" :rules="[{ required: true, message: '请输入11位数字' }]">
              <el-input v-model="newContact.phone" placeholder="请输入11位数字" type="tel" clearable @input="filterPhone"/>
            </el-form-item>
          </el-col>
          <el-col :span="8">
            <el-form-item label="邮箱">
              <el-input v-model="newContact.email" placeholder="请输入邮箱" type="email" clearable />
            </el-form-item>
          </el-col>
        </el-row>
        <el-form-item>
          <el-button type="primary" @click="addContact" :loading="isLoading">
            <el-icon><Plus /></el-icon> 添加联系人
          </el-button>
        </el-form-item>
      </el-form>
    </el-card>

    <!-- 联系人列表 -->
    <el-card class="list-card" shadow="always" v-if="contacts.length > 0">
      <template #header>
        <div class="header-content">
          <span>联系人列表</span>
        </div>
      </template>

      <el-table :data="filteredContacts" border style="width: 100%">
        <el-table-column prop="name" label="姓名" width="180" />
        <el-table-column prop="phone" label="电话" width="180" />
        <el-table-column prop="email" label="邮箱" />
        <el-table-column label="操作" width="200">
          <template #default="scope">
            <el-button 
              type="success" 
              size="small" 
              @click="editContact(scope.row)" 
            >编辑</el-button>
            <el-button
              type="danger"
              size="small" 
        
              @click="deleteContact(scope.row.id)">删除</el-button>
             
            
          </template>
        </el-table-column>
      </el-table>
    </el-card>

    <!-- 空状态提示 -->
    <el-empty 
      description="暂无联系人数据" 
      v-else
      style="margin: 50px 0;"
    >
      <template #image>
        <el-image src="https://element-plus.org/images/empty.svg" />
      </template>
    </el-empty>

    <!-- 编辑弹窗 -->
    <el-dialog 
      title="编辑联系人" 
      v-model="isEditing" 
      width="200px"
      :close-on-click-modal="false"
    >
      <el-form :model="editContactData" label-width="60px":rules="formRules"   ref="editFormRef">
        <el-form-item label="姓名" :rules="[{ required: true, message: '请输入姓名' }]">
          <el-input v-model="editContactData.name" />
        </el-form-item>
        <el-form-item label="电话" :rules="[{ required: true, message: '请输入电话' }]">
          <el-input v-model="editContactData.phone" type="tel" @input="filterPhone"/>
        </el-form-item>
        <el-form-item label="邮箱">
          <el-input v-model="editContactData.email" type="email" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="isEditing = false">取消</el-button>
        <el-button type="primary" @click="saveEdit">保存修改</el-button>
      </template>
    </el-dialog>

    <!-- 确认删除弹窗 -->
    <el-dialog 
      title="提示" 
      v-model="showDeleteConfirm" 
      width="30%"
      :close-on-click-modal="false"
    >
      <span>确定要删除该联系人吗？</span>
      <template #footer>
        <el-button @click="showDeleteConfirm = false">取消</el-button>
        <el-button type="danger" @click="confirmDelete">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'
import { Plus, Delete, Search } from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'

// 后端API地址
const API_URL = 'http://localhost:3000/api/contacts'

// 状态管理
const contacts = ref([])
const newContact = ref({ name: '', phone: '', email: '' })
const isEditing = ref(false)
const editContactData = ref({ id: '', name: '', phone: '', email: '' })
const isLoading = ref(false)
const searchKeyword = ref('')
const showDeleteConfirm = ref(false)
const deleteId = ref('')
const addFormRef = ref(null)
const editFormRef = ref(null)

// 获取联系人列表
const fetchContacts = async () => {
  try {
    const res = await axios.get(API_URL)
    contacts.value = res.data
  } catch (error) {
    ElMessage.error('获取联系人列表失败')
    console.error('获取联系人列表失败:', error)
  }
}

// 在组件挂载时获取联系人列表
onMounted(() => {
  fetchContacts()
})

const formRules = ref({
  name:[
    {required:true,message:'请输入姓名',trigger:'blur'}
  ],
  phone:[
    {required:true,message:'请输入电话号码',trigger:'blur'}
  ]
})
const filterPhone = (value) => {
  if(value.target){
    value.target.value = value.target.value.replace(/\D/g, '')
  }
}

// 添加联系人
const addContact = async () => {
  // 首先进行表单验证
  const valid = await addFormRef.value.validate()
  if (!valid) {
    ElMessage.warning('请填写必填项')
    return
  }
  
  // 额外的前端校验
  if (!newContact.value.name.trim()) {
    ElMessage.warning('姓名不能为空')
    return
  }
  
  if (!newContact.value.phone.trim() || newContact.value.phone.length !== 11) {
    ElMessage.warning('请输入11位手机号码')
    return
  }
  
  isLoading.value = true
  try {
    await axios.post(API_URL, newContact.value)
    newContact.value = { name: '', phone: '', email: '' }
    ElMessage.success('添加成功')
    // 添加成功后重新获取联系人列表
    await fetchContacts()
  } catch (error) {
    ElMessage.error('添加失败')
  } finally {
    isLoading.value = false
  }
}

// 编辑联系人
const editContact = (contact) => {
  
  isEditing.value = true
  editContactData.value = { ...contact }
}


const saveEdit = async () => {
  const valid = await editFormRef.value.validate()
  if (!valid) return
  if (!editContactData.value.name || !editContactData.value.phone) {
    ElMessage.warning('姓名和电话为必填项')
    return
  }

  try {
    await axios.put(`${API_URL}/${editContactData.value.id}`, editContactData.value)
    const index = contacts.value.findIndex(c => c.id === editContactData.value.id)
    contacts.value[index] = editContactData.value
    isEditing.value = false
    ElMessage.success('修改成功')
  } catch (error) {
    ElMessage.error('修改失败')
  }
}

// 显示删除确认
const deleteContact = (id) => {
  showDeleteConfirm.value = true
  deleteId.value = id
}

// 确认删除
const confirmDelete = async () => {
  try {
    await axios.delete(`${API_URL}/${deleteId.value}`)
    contacts.value = contacts.value.filter(c => c.id !== deleteId.value)
    showDeleteConfirm.value = false
    ElMessage.success('删除成功')
  } catch (error) {
    ElMessage.error('删除失败')
  }
}

// 过滤联系人列表的计算属性
const filteredContacts = computed(() => {
  if (!searchKeyword.value.trim()) {
    return contacts.value
  }
  const keyword = searchKeyword.value.toLowerCase()
  return contacts.value.filter(contact => 
    contact.name.toLowerCase().includes(keyword) || 
    contact.phone.includes(keyword) || 
    (contact.email && contact.email.toLowerCase().includes(keyword))
  )
})
</script>

<style scoped>

.container {
  max-width: 1200px;
  margin: 20px auto;
  padding: 0 20px;
  
}

.form-card {
  margin-bottom: 20px;
  background-color: #a9dcc0;
}

.add-form {
  margin-top: 10px;
 
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  
}

.list-card {
  margin-top: 20px;
  
}
</style>