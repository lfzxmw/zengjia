<template>
  <div class="page">
    <div class="toolbar">
      <el-button type="primary" @click="openAdd">新增</el-button>
      <div class="search-box">
        <el-input v-model="query" placeholder="请输入用户名" clearable style="width: 220px"></el-input>
        <el-button type="primary" @click="onSearch">搜索</el-button>
      </div>
    </div>
    <div class="table-card">
      <el-table :data="pageList" border style="width: 100%">
        <el-table-column prop="name" label="姓名" min-width="120"></el-table-column>
        <el-table-column prop="age" label="年龄" min-width="80"></el-table-column>
        <el-table-column prop="gender" label="性别" min-width="80"></el-table-column>
        <el-table-column prop="birthdate" label="出生日期" min-width="140"></el-table-column>
        <el-table-column prop="address" label="地址" min-width="360"></el-table-column>
        <el-table-column label="操作" width="180">
          <template slot-scope="scope">
            <el-button type="primary" size="mini" @click="openEdit(scope.row)">编辑</el-button>
            <el-button type="danger" size="mini" @click="onDelete(scope.row)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>
    <div class="footer">
      <el-pagination
        layout="prev, pager, next, jumper, total"
        :total="total"
        :page-size="pageSize"
        :current-page="currentPage"
        @current-change="onPageChange">
      </el-pagination>
    </div>

    <el-dialog :title="editingId ? '编辑用户' : '新增用户'" :visible.sync="dialogVisible" width="520px">
      <el-form ref="formRef" :model="form" :rules="rules" label-width="90px">
        <el-form-item label="姓名" prop="name">
          <el-input v-model="form.name"></el-input>
        </el-form-item>
        <el-form-item label="年龄" prop="age">
          <el-input v-model.number="form.age" type="number" min="0"></el-input>
        </el-form-item>
        <el-form-item label="性别" prop="gender">
          <el-select v-model="form.gender" placeholder="请选择">
            <el-option label="男" value="男"></el-option>
            <el-option label="女" value="女"></el-option>
          </el-select>
        </el-form-item>
        <el-form-item label="出生日期" prop="birthdate">
          <el-date-picker
            v-model="form.birthdate"
            type="date"
            placeholder="选择日期"
            format="yyyy-MM-dd"
            value-format="yyyy-MM-dd">
          </el-date-picker>
        </el-form-item>
        <el-form-item label="地址" prop="address">
          <el-input v-model="form.address"></el-input>
        </el-form-item>
      </el-form>
      <span slot="footer" class="dialog-footer">
        <el-button @click="dialogVisible=false">取 消</el-button>
        <el-button type="primary" @click="onSubmit">确 定</el-button>
      </span>
    </el-dialog>
  </div>
</template>

<script>
export default {
  name: 'HomeView',
  data() {
    return {
      users: [],
      query: '',
      pageSize: 10,
      currentPage: 1,
      dialogVisible: false,
      editingId: null,
      form: { id: null, name: '', age: null, gender: '', birthdate: '', address: '' },
      rules: {
        name: [{ required: true, message: '请输入姓名', trigger: 'blur' }],
        age: [
          { required: true, message: '请输入年龄', trigger: 'blur' },
          { type: 'number', message: '年龄需为数字', trigger: 'blur' }
        ],
        gender: [{ required: true, message: '请选择性别', trigger: 'change' }],
        birthdate: [{ required: true, message: '请选择出生日期', trigger: 'change' }],
        address: [{ required: true, message: '请输入地址', trigger: 'blur' }]
      }
    }
  },
  computed: {
    filtered() {
      const q = this.query.trim()
      if (!q) return this.users
      return this.users.filter(u => u.name.includes(q))
    },
    total() {
      return this.filtered.length
    },
    pageList() {
      const start = (this.currentPage - 1) * this.pageSize
      return this.filtered.slice(start, start + this.pageSize)
    }
  },
  created() {
    this.load()
  },
  methods: {
    load() {
      const saved = localStorage.getItem('vue2-users')
      if (saved) {
        this.users = JSON.parse(saved)
        return
      }
      this.users = [
        { id: 1, name: '赵艳', age: 54, gender: '女', birthdate: '1985-03-15', address: '贵州省 铜仁市 印江土家族苗族自治县' },
        { id: 2, name: '姜霞', age: 29, gender: '女', birthdate: '2010-09-16', address: '河南省 开封市 金明区' },
        { id: 3, name: '徐秀兰', age: 59, gender: '女', birthdate: '2018-05-04', address: '湖北省 随州市 广水市' },
        { id: 4, name: '傅杰', age: 60, gender: '女', birthdate: '2015-06-30', address: '海南省 三亚市' },
        { id: 5, name: '曹超', age: 33, gender: '女', birthdate: '2006-08-08', address: '山西省 运城市 平陆县' },
        { id: 6, name: '吕晨', age: 28, gender: '女', birthdate: '2012-09-29', address: '香港特别行政区 九龙 黄大仙区' },
        { id: 7, name: '王明', age: 21, gender: '女', birthdate: '1986-11-04', address: '安徽省 合肥市 蜀山区' },
        { id: 8, name: '陈霞', age: 58, gender: '女', birthdate: '1977-03-28', address: '山西省 晋城市 泽州县' },
        { id: 9, name: '康盈', age: 26, gender: '女', birthdate: '2010-05-09', address: '香港特别行政区 九龙 深水埗区' },
        { id: 10, name: '胡洋', age: 22, gender: '女', birthdate: '2006-03-21', address: '云南省 西双版纳傣族自治州 勐腊县' },
        { id: 11, name: '李雷', age: 31, gender: '男', birthdate: '1993-02-13', address: '北京市 海淀区' },
        { id: 12, name: '韩梅', age: 27, gender: '女', birthdate: '1997-10-20', address: '上海市 浦东新区' }
      ]
      this.save()
    },
    save() {
      localStorage.setItem('vue2-users', JSON.stringify(this.users))
    },
    openAdd() {
      this.editingId = null
      this.form = { id: null, name: '', age: null, gender: '', birthdate: '', address: '' }
      this.dialogVisible = true
      this.$nextTick(() => this.$refs.formRef && this.$refs.formRef.clearValidate())
    },
    openEdit(row) {
      this.editingId = row.id
      this.form = Object.assign({}, row)
      this.dialogVisible = true
      this.$nextTick(() => this.$refs.formRef && this.$refs.formRef.clearValidate())
    },
    onDelete(row) {
      this.$confirm('确认删除该用户吗？', '提示', { type: 'warning' })
        .then(() => {
          this.users = this.users.filter(u => u.id !== row.id)
          this.save()
          if (this.currentPage > Math.ceil(this.total / this.pageSize) && this.currentPage > 1) {
            this.currentPage = this.currentPage - 1
          }
          this.$message.success('删除成功')
        })
        .catch(() => {})
    },
    onSubmit() {
      this.$refs.formRef.validate(valid => {
        if (!valid) return
        if (this.editingId) {
          const idx = this.users.findIndex(u => u.id === this.editingId)
          if (idx !== -1) this.$set(this.users, idx, Object.assign({}, this.form))
          this.$message.success('更新成功')
        } else {
          const nextId = this.users.length ? Math.max.apply(null, this.users.map(u => u.id)) + 1 : 1
          this.users.push(Object.assign({}, this.form, { id: nextId }))
          this.$message.success('新增成功')
        }
        this.save()
        this.dialogVisible = false
      })
    },
    onSearch() {
      this.currentPage = 1
    },
    onPageChange(page) {
      this.currentPage = page
    }
  }
}
</script>

<style scoped>
.page { max-width: 1100px; margin: 24px auto; }
.toolbar { display: flex; justify-content: space-between; align-items: center; padding: 12px; background: #fff; border: 1px solid #ebeef5; border-bottom: none; }
.table-card { background: #fff; border: 1px solid #ebeef5; }
.search-box { display: flex; align-items: center; gap: 8px; }
.footer { display: flex; justify-content: flex-end; padding: 12px; background: #fff; border: 1px solid #ebeef5; border-top: none; }
.el-table .cell { white-space: nowrap; }
body { background: #f5f7fa; }
</style>
