<script setup>
import { ref, computed, onMounted } from 'vue'
import { createClient } from '@supabase/supabase-js'

const SUPABASE_URL = 'https://vvqbdehfzdurqrsjycxe.supabase.co'
const SUPABASE_KEY = 'sb_publishable_1De_e5yTvA11KSwZBNBjOA_-5vYf3Xy'

const supabase = createClient(
  SUPABASE_URL,
  SUPABASE_KEY
)

const orders = ref([])
const reports = ref([])

const currentUser = ref(null)

const loginForm = ref({
  username: '',
  password: ''
})

const searchQuery = ref('')

const newOrder = ref({
  name: '',
  phone: '',
  device: '',
  issue: '',
  price: null,
  status: 'قيد الانتظار',
  order_number: '',
  month_name: new Date().toLocaleDateString('ar-EG', {
    month: 'long',
    year: 'numeric'
  })
})
const isLoggedIn = computed(() => currentUser.value)

const isAdmin = computed(() =>
  currentUser.value?.role === 'admin'
)

const login = async () => {
  const { data, error } = await supabase
    .from('users')
    .select('*')
    .eq('username', loginForm.value.username)
    .eq('password', loginForm.value.password)
    .single()

  if (error || !data) {
    alert('بيانات الدخول غير صحيحة')
    return
  }

  currentUser.value = data

  localStorage.setItem(
    'currentUser',
    JSON.stringify(data)
  )
}

const logout = () => {
  currentUser.value = null

  localStorage.removeItem(
    'currentUser'
  )
}

const getCurrentMonth = () => {
  const date = new Date()

  return `${date.getMonth() + 1}-${date.getFullYear()}`
}

const generateOrderNumber = () => {
  return '2M-' + Date.now()
}

const fetchOrders = async () => {
  const { data, error } = await supabase
    .from('orders')
    .select('*')
    .order('created_at', {
      ascending: false
    })

  if (!error) {
    orders.value = data
  }
}

const fetchReports = async () => {
  const { data, error } = await supabase
    .from('monthly_reports')
    .select('*')
    .order('created_at', {
      ascending: false
    })

  if (!error) {
    reports.value = data
  }
}

const addOrder = async () => {
  const now = new Date()

  const orderData = {
    ...newOrder.value,
    order_number:
      generateOrderNumber(),
    received_at:
      now.toLocaleString('ar-EG'),
    month_name:
      getCurrentMonth()
  }

  const { data, error } =
    await supabase
      .from('orders')
      .insert([orderData])
      .select()

  if (!error) {
    orders.value.unshift(data[0])

    updateMonthlyReport()

    newOrder.value = {
      name: '',
      phone: '',
      device: '',
      issue: '',
      price: null,
      status: 'قيد الانتظار',
      order_number: '',
      received_at: '',
      delivered_at: '',
      month_name: ''
    }
  }
}

const updateStatus = async (
  id,
  newStatus
) => {
  let updateData = {
    status: newStatus
  }

  if (
    newStatus ===
    'تم التسليم'
  ) {
    updateData.delivered_at =
      new Date().toLocaleString(
        'ar-EG'
      )
  }

  const { error } =
    await supabase
      .from('orders')
      .update(updateData)
      .eq('id', id)

  if (!error) {
    const index =
      orders.value.findIndex(
        o => o.id === id
      )

    if (index !== -1) {
      Object.assign(
        orders.value[index],
        updateData
      )
    }
  }
}

const deleteOrder = async id => {
  if (!confirm('حذف السجل؟'))
    return

  const { error } =
    await supabase
      .from('orders')
      .delete()
      .eq('id', id)

  if (!error) {
    orders.value =
      orders.value.filter(
        o => o.id !== id
      )
  }
}

const sendWhatsApp = order => {
  const phone =
    order.phone?.replace(
      /\D/g,
      ''
    )

  const message = `
📋 بيانات الصيانة

👤 العميل: ${order.name}
🎮 الجهاز: ${order.device}
🔧 العطل: ${order.issue}
💰 التكلفة: ${order.price} ج.م
📌 الحالة: ${order.status}

رقم الأوردر:
${order.order_number}
`

  window.open(
    `https://wa.me/2${phone}?text=${encodeURIComponent(
      message
    )}`,
    '_blank'
  )
}

const printReceipt = order => {
  const receipt = `
  <html dir="rtl">
  <head>
  <meta charset="UTF-8">
  <title>بون استلام</title>
  </head>

  <body style="font-family:Arial;padding:20px;text-align:center">

  <h2>2M STORE</h2>

  <hr>

  <p>رقم الأوردر:
  ${order.order_number}</p>

  <p>العميل:
  ${order.name}</p>

  <p>الهاتف:
  ${order.phone}</p>

  <p>الجهاز:
  ${order.device}</p>

  <p>العطل:
  ${order.issue}</p>

  <p>التكلفة:
  ${order.price} ج.م</p>

  <p>تاريخ الاستلام:
  ${order.received_at}</p>

  <hr>

  <h4>
  شكراً لتعاملكم معنا
  </h4>

  </body>
  </html>
  `

  const win = window.open(
    '',
    '',
    'width=800,height=700'
  )

  win.document.write(receipt)
  win.document.close()
  win.print()
}

const updateMonthlyReport =
  async () => {
    const month =
      getCurrentMonth()

    const monthOrders =
      orders.value.filter(
        o =>
          o.month_name === month
      )

    const totalSales =
      monthOrders.reduce(
        (sum, order) =>
          sum +
          (Number(
            order.price
          ) || 0),
        0
      )

    const totalOrders =
      monthOrders.length

    const { data } =
      await supabase
        .from(
          'monthly_reports'
        )
        .select('*')
        .eq(
          'month_name',
          month
        )
        .single()

    if (data) {
      await supabase
        .from(
          'monthly_reports'
        )
        .update({
          total_sales:
            totalSales,
          total_orders:
            totalOrders
        })
        .eq('id', data.id)
    } else {
      await supabase
        .from(
          'monthly_reports'
        )
        .insert([
          {
            month_name:
              month,
            total_sales:
              totalSales,
            total_orders:
              totalOrders
          }
        ])
    }

    fetchReports()
  }

const totalEarnings =
  computed(() =>
    orders.value.reduce(
      (sum, order) =>
        sum +
        (Number(
          order.price
        ) || 0),
      0
    )
  )

const pendingDevices =
  computed(
    () =>
      orders.value.filter(
        o =>
          o.status !==
          'تم التسليم'
      ).length
  )

const filteredOrders =
  computed(() => {
    if (
      !searchQuery.value
    )
      return orders.value

    const q =
      searchQuery.value.toLowerCase()

    return orders.value.filter(
      order =>
        order.name
          ?.toLowerCase()
          .includes(q) ||
        order.device
          ?.toLowerCase()
          .includes(q) ||
        order.phone?.includes(
          searchQuery.value
        ) ||
        order.order_number
          ?.toLowerCase()
          .includes(q)
    )
  })

onMounted(() => {
  fetchOrders()
  fetchReports()

  const savedUser =
    localStorage.getItem(
      'currentUser'
    )

  if (savedUser) {
    currentUser.value =
      JSON.parse(savedUser)
  }
})
</script>
<template>

  <!-- شاشة تسجيل الدخول -->

  <div
    v-if="!isLoggedIn"
    class="login-page"
  >
    <div class="login-card">

      <h1>2M STORE</h1>

      <p>
        نظام إدارة الصيانة
      </p>

      <input
        v-model="loginForm.username"
        placeholder="اسم المستخدم"
        class="input"
      />

      <input
        v-model="loginForm.password"
        type="password"
        placeholder="كلمة المرور"
        class="input"
      />

      <button
        @click="login"
        class="login-btn"
      >
        تسجيل الدخول
      </button>

    </div>
  </div>

  <!-- التطبيق -->

  <div
    v-else
    class="app"
  >

    <!-- Header -->

    <div class="topbar">

      <div>
        <h2>
          2M STORE
        </h2>

        <small>
          مرحباً
          {{ currentUser.username }}
        </small>
      </div>

      <button
        @click="logout"
        class="danger-btn"
      >
        تسجيل الخروج
      </button>

    </div>

    <!-- إحصائيات الأدمن -->

    <div
      v-if="isAdmin"
      class="stats-grid"
    >

      <div class="stat-card income">

        <span>
          إجمالي الدخل
        </span>

        <h2>
          {{ totalEarnings }}
          ج.م
        </h2>

      </div>

      <div class="stat-card devices">

        <span>
          أجهزة داخل المحل
        </span>

        <h2>
          {{ pendingDevices }}
        </h2>

      </div>

    </div>

    <!-- المحتوى -->

    <div class="content-grid">

      <!-- إضافة جهاز -->

      <section class="card">

        <h3>
          ➕ تسجيل جهاز
        </h3>

        <form
          @submit.prevent="addOrder"
        >

          <input
            v-model="newOrder.name"
            placeholder="اسم العميل"
            class="input"
            required
          />

          <input
            v-model="newOrder.phone"
            placeholder="رقم الهاتف"
            class="input"
            required
          />

          <input
            v-model="newOrder.device"
            placeholder="نوع الجهاز"
            class="input"
            required
          />

          <textarea
            v-model="newOrder.issue"
            placeholder="وصف العطل"
            class="input"
            rows="4"
            required
          />

          <input
            v-model="newOrder.price"
            type="number"
            placeholder="التكلفة"
            class="input"
            required
          />

          <button
            type="submit"
            class="primary-btn"
          >
            حفظ الجهاز
          </button>

        </form>

      </section>

      <!-- الجدول -->

      <section class="card">

        <div class="table-header">

          <h3>
            سجل الأجهزة
          </h3>

          <input
            v-model="searchQuery"
            placeholder="بحث..."
            class="search"
          />

        </div>

        <div class="table-wrapper">

          <table>

            <thead>

              <tr>

                <th>
                  العميل
                </th>

                <th>
                  الجهاز
                </th>

                <th>
                  السعر
                </th>

                <th>
                  الحالة
                </th>

                <th>
                  إجراءات
                </th>

              </tr>

            </thead>

            <tbody>

              <tr
                v-for="order in filteredOrders"
                :key="order.id"
              >

                <td>

                  <strong>
                    {{ order.name }}
                  </strong>

                  <br>

                  {{ order.phone }}

                  <br>

                  <small>
                    #
                    {{ order.order_number }}
                  </small>

                </td>

                <td>

                  {{ order.device }}

                  <br>

                  <small>
                    {{ order.issue }}
                  </small>

                </td>

                <td>

                  {{ order.price }}
                  ج.م

                </td>

                <td>

                  <select
                    :value="order.status"
                    @change="updateStatus(
                      order.id,
                      $event.target.value
                    )"
                  >

                    <option>
                      قيد الانتظار
                    </option>

                    <option>
                      جاري الإصلاح
                    </option>

                    <option>
                      تم التصليح
                    </option>

                    <option>
                      تم التسليم
                    </option>

                  </select>

                </td>

                <td class="actions">

                  <button
                    class="whatsapp-btn"
                    @click="
                    sendWhatsApp(order)
                    "
                  >
                    💬
                  </button>

                  <button
                    class="print-btn"
                    @click="
                    printReceipt(order)
                    "
                  >
                    🖨️
                  </button>

                  <button
                    class="delete-btn"
                    @click="
                    deleteOrder(order.id)
                    "
                  >
                    🗑️
                  </button>

                </td>

              </tr>

            </tbody>

          </table>

        </div>

      </section>

    </div>

    <!-- التقارير الشهرية -->

    <section
      v-if="isAdmin"
      class="card"
    >

      <h3>
        التقارير الشهرية
      </h3>

      <table>

        <thead>

          <tr>

            <th>
              الشهر
            </th>

            <th>
              المبيعات
            </th>

            <th>
              عدد الأجهزة
            </th>

          </tr>

        </thead>

        <tbody>

          <tr
            v-for="report in reports"
            :key="report.id"
          >

            <td>
              {{ report.month_name }}
            </td>

            <td>
              {{ report.total_sales }}
            </td>

            <td>
              {{ report.total_orders }}
            </td>

          </tr>

        </tbody>

      </table>

    </section>

  </div>

</template>
<style scoped>

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
}

body{
  font-family:'Segoe UI',sans-serif;
}

.app{
  min-height:100vh;
  background:#0f172a;
  color:white;
  padding:20px;
}

.login-page{
  min-height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  background:#0f172a;
}

.login-card{
  width:100%;
  max-width:400px;
  background:#1e293b;
  padding:30px;
  border-radius:20px;
  text-align:center;
  box-shadow:0 10px 30px rgba(0,0,0,.3);
}

.login-card h1{
  color:#38bdf8;
  margin-bottom:10px;
}

.login-card p{
  color:#94a3b8;
  margin-bottom:20px;
}

.input{
  width:100%;
  padding:14px;
  margin-bottom:12px;
  border:none;
  border-radius:10px;
  background:#0f172a;
  color:white;
  outline:none;
  border:1px solid #334155;
}

.input:focus{
  border-color:#38bdf8;
}

.login-btn,
.primary-btn{
  width:100%;
  padding:14px;
  border:none;
  border-radius:10px;
  cursor:pointer;
  background:#0ea5e9;
  color:white;
  font-weight:bold;
  transition:.3s;
}

.login-btn:hover,
.primary-btn:hover{
  opacity:.9;
}

.topbar{
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:25px;
}

.topbar h2{
  color:#38bdf8;
}

.danger-btn{
  background:#ef4444;
  border:none;
  color:white;
  padding:10px 15px;
  border-radius:8px;
  cursor:pointer;
}

.stats-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:15px;
  margin-bottom:20px;
}

.stat-card{
  padding:20px;
  border-radius:15px;
}

.income{
  background:linear-gradient(
    135deg,
    #0ea5e9,
    #0284c7
  );
}

.devices{
  background:linear-gradient(
    135deg,
    #f59e0b,
    #d97706
  );
}

.stat-card span{
  display:block;
  opacity:.8;
  margin-bottom:10px;
}

.content-grid{
  display:grid;
  grid-template-columns:350px 1fr;
  gap:20px;
}

.card{
  background:#1e293b;
  padding:20px;
  border-radius:18px;
  box-shadow:
  0 5px 15px rgba(0,0,0,.2);
}

.card h3{
  margin-bottom:15px;
  color:#38bdf8;
}

.search{
  padding:12px;
  border:none;
  border-radius:10px;
  background:#0f172a;
  color:white;
  border:1px solid #334155;
  width:250px;
}

.table-header{
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:15px;
}

.table-wrapper{
  overflow-x:auto;
}

table{
  width:100%;
  border-collapse:collapse;
}

th{
  background:#0f172a;
  color:#38bdf8;
}

th,
td{
  padding:12px;
  text-align:right;
  border-bottom:1px solid #334155;
}

select{
  padding:8px;
  background:#0f172a;
  color:white;
  border:1px solid #334155;
  border-radius:8px;
}

.actions{
  display:flex;
  gap:5px;
}

.whatsapp-btn{
  background:#25D366;
  border:none;
  color:white;
  padding:8px 12px;
  border-radius:8px;
  cursor:pointer;
}

.print-btn{
  background:#0ea5e9;
  border:none;
  color:white;
  padding:8px 12px;
  border-radius:8px;
  cursor:pointer;
}

.delete-btn{
  background:#ef4444;
  border:none;
  color:white;
  padding:8px 12px;
  border-radius:8px;
  cursor:pointer;
}

.whatsapp-btn:hover,
.print-btn:hover,
.delete-btn:hover{
  opacity:.85;
}

@media(max-width:900px){

  .content-grid{
    grid-template-columns:1fr;
  }

  .table-header{
    flex-direction:column;
    gap:10px;
    align-items:stretch;
  }

  .search{
    width:100%;
  }

  .topbar{
    flex-direction:column;
    gap:15px;
    align-items:flex-start;
  }

}

@media(max-width:600px){

  .app{
    padding:12px;
  }

  .card{
    padding:15px;
  }

  th,
  td{
    padding:8px;
    font-size:13px;
  }

  .actions{
    flex-wrap:wrap;
  }

}

</style>
