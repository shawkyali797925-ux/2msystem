<script setup>
import { ref, onMounted, computed } from 'vue'
import { createClient } from '@supabase/supabase-js'

const SUPABASE_URL = 'https://vvqbdehfzdurqrsjycxe.supabase.co'
const SUPABASE_KEY = 'sb_publishable_1De_e5yTvA11KSwZBNBjOA_-5vYf3Xy'

const supabase = createClient(
  SUPABASE_URL,
  SUPABASE_KEY
)

const orders = ref([])

const newOrder = ref({
  name: '',
  phone: '',
  device: '',
  issue: '',
  price: null,
  status: 'قيد الانتظار'
})

const searchQuery = ref('')

// جلب البيانات
const fetchOrders = async () => {
  const { data, error } = await supabase
    .from('orders')
    .select('*')
    .order('created_at', { ascending: false })

  if (!error) {
    orders.value = data
  }
}

// إضافة جهاز
const addOrder = async () => {
  const { data, error } = await supabase
    .from('orders')
    .insert([newOrder.value])
    .select()

  if (!error) {
    orders.value.unshift(data[0])

    newOrder.value = {
      name: '',
      phone: '',
      device: '',
      issue: '',
      price: null,
      status: 'قيد الانتظار'
    }
  }
}

// تحديث الحالة
const updateStatus = async (id, newStatus) => {
  const { error } = await supabase
    .from('orders')
    .update({ status: newStatus })
    .eq('id', id)

  if (!error) {
    const index = orders.value.findIndex(
      o => o.id === id
    )

    if (index !== -1) {
      orders.value[index].status = newStatus
    }
  }
}

// حذف سجل
const deleteOrder = async (id) => {
  if (!confirm('حذف السجل؟')) return

  const { error } = await supabase
    .from('orders')
    .delete()
    .eq('id', id)

  if (!error) {
    orders.value = orders.value.filter(
      o => o.id !== id
    )
  }
}

// واتساب
const sendWhatsApp = (order) => {
  const phone = order.phone?.replace(/\D/g, '')

  const message = `
📋 بيانات الصيانة

👤 العميل: ${order.name}
🎮 الجهاز: ${order.device}
🔧 العطل: ${order.issue}
💰 التكلفة: ${order.price} ج.م
📌 الحالة: ${order.status}
`

  window.open(
    `https://wa.me/2${phone}?text=${encodeURIComponent(message)}`,
    '_blank'
  )
}

// طباعة فاتورة
const printReceipt = (order) => {
  const receipt = `
<html dir="rtl">
<head>
<meta charset="UTF-8">
<title>بون استلام</title>

<style>
body{
font-family:Arial;
padding:20px;
text-align:center;
}

h2{
margin-bottom:20px;
}

p{
font-size:18px;
margin:10px 0;
}
</style>
</head>

<body>

<h2>2M STORE</h2>

<hr>

<p>العميل: ${order.name}</p>
<p>الموبايل: ${order.phone}</p>
<p>الجهاز: ${order.device}</p>
<p>العطل: ${order.issue}</p>
<p>التكلفة: ${order.price} ج.م</p>
<p>الحالة: ${order.status}</p>

<hr>

<p>شكراً لتعاملكم معنا ❤️</p>

</body>
</html>
`

  const win = window.open(
    '',
    '',
    'width=700,height=800'
  )

  win.document.write(receipt)
  win.document.close()
  win.print()
}

// إحصائيات
const totalEarnings = computed(() =>
  orders.value.reduce(
    (sum, o) =>
      sum + (Number(o.price) || 0),
    0
  )
)

const pendingDevices = computed(() =>
  orders.value.filter(
    o => o.status !== 'تم التسليم'
  ).length
)

// بحث
const filteredOrders = computed(() => {
  if (!searchQuery.value) {
    return orders.value
  }

  const q = searchQuery.value.toLowerCase()

  return orders.value.filter(order =>
    order.name?.toLowerCase().includes(q) ||
    order.device?.toLowerCase().includes(q)
  )
})

onMounted(() => {
  fetchOrders()
})
</script>

<template>
  <div
    dir="rtl"
    style="
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: #0f172a;
      color: white;
      min-height: 100vh;
      padding: 20px;
    "
  >

    <!-- الإحصائيات -->
    <div
      style="
        display:grid;
        grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
        gap:20px;
        margin-bottom:30px;
      "
    >
      <div
        style="
          background:linear-gradient(135deg,#0891b2,#0e7490);
          padding:20px;
          border-radius:15px;
          text-align:center;
        "
      >
        <p style="margin:0;font-size:14px;opacity:.8;">
          إجمالي الدخل
        </p>

        <h2 style="margin:10px 0 0 0;">
          {{ totalEarnings }} ج.م
        </h2>
      </div>

      <div
        style="
          background:#1e293b;
          padding:20px;
          border-radius:15px;
          text-align:center;
          border:1px solid #334155;
        "
      >
        <p
          style="
            margin:0;
            font-size:14px;
            color:#94a3b8;
          "
        >
          أجهزة في المحل
        </p>

        <h2
          style="
            margin:10px 0 0 0;
            color:#fbbf24;
          "
        >
          {{ pendingDevices }}
        </h2>
      </div>
    </div>

    <div
      style="
        display:grid;
        grid-template-columns:1fr 2.5fr;
        gap:30px;
      "
    >

      <!-- تسجيل جهاز -->
      <section
        style="
          background:#1e293b;
          padding:25px;
          border-radius:15px;
          height:fit-content;
        "
      >
        <h3
          style="
            margin-top:0;
            color:#22d3ee;
          "
        >
          ➕ تسجيل جهاز جديد
        </h3>

        <form @submit.prevent="addOrder">

          <div style="margin-bottom:15px;">
            <label
              style="
                display:block;
                font-size:12px;
                color:#94a3b8;
                margin-bottom:5px;
              "
            >
              اسم العميل
            </label>

            <input
              v-model="newOrder.name"
              type="text"
              required
              style="
                width:100%;
                padding:12px;
                background:#0f172a;
                border:1px solid #334155;
                color:white;
                border-radius:8px;
              "
            />
          </div>

          <div style="margin-bottom:15px;">
            <label
              style="
                display:block;
                font-size:12px;
                color:#94a3b8;
                margin-bottom:5px;
              "
            >
              رقم الموبايل
            </label>

            <input
              v-model="newOrder.phone"
              type="tel"
              required
              placeholder="01xxxxxxxxx"
              style="
                width:100%;
                padding:12px;
                background:#0f172a;
                border:1px solid #334155;
                color:white;
                border-radius:8px;
              "
            />
          </div>

          <div style="margin-bottom:15px;">
            <label
              style="
                display:block;
                font-size:12px;
                color:#94a3b8;
                margin-bottom:5px;
              "
            >
              نوع الجهاز
            </label>

            <input
              v-model="newOrder.device"
              type="text"
              required
              style="
                width:100%;
                padding:12px;
                background:#0f172a;
                border:1px solid #334155;
                color:white;
                border-radius:8px;
              "
            />
          </div>

          <div style="margin-bottom:15px;">
            <label
              style="
                display:block;
                font-size:12px;
                color:#94a3b8;
                margin-bottom:5px;
              "
            >
              العطل
            </label>

            <textarea
              v-model="newOrder.issue"
              rows="3"
              required
              style="
                width:100%;
                padding:12px;
                background:#0f172a;
                border:1px solid #334155;
                color:white;
                border-radius:8px;
              "
            ></textarea>
          </div>

          <div style="margin-bottom:15px;">
            <label
              style="
                display:block;
                font-size:12px;
                color:#94a3b8;
                margin-bottom:5px;
              "
            >
              التكلفة المتوقعة
            </label>

            <input
              v-model="newOrder.price"
              type="number"
              required
              style="
                width:100%;
                padding:12px;
                background:#0f172a;
                border:1px solid #334155;
                color:white;
                border-radius:8px;
              "
            />
          </div>

          <button
            type="submit"
            style="
              width:100%;
              background:#06b6d4;
              color:white;
              padding:14px;
              border:none;
              border-radius:8px;
              cursor:pointer;
              font-weight:bold;
              font-size:16px;
            "
          >
            حفظ الجهاز في السيستم ✅
          </button>

        </form>
      </section>

      <!-- الجدول -->
      <section
        style="
          background:#1e293b;
          padding:25px;
          border-radius:15px;
        "
      >

        <h3 style="margin-top:0;">
          سجل الصيانة والمبيعات
        </h3>

        <div style="margin-bottom:20px;">
          <input
            v-model="searchQuery"
            type="text"
            placeholder="🔍 ابحث باسم العميل أو نوع الجهاز"
            style="
              width:100%;
              padding:12px;
              background:#0f172a;
              border:1px solid #334155;
              color:white;
              border-radius:8px;
            "
          />
        </div>

        <table
          style="
            width:100%;
            border-collapse:collapse;
          "
        >
          <thead>
            <tr
              style="
                text-align:right;
                color:#94a3b8;
                border-bottom:1px solid #334155;
              "
            >
              <th style="padding:15px 10px;">
                العميل / الجهاز
              </th>

              <th style="padding:15px 10px;">
                السعر
              </th>

              <th style="padding:15px 10px;">
                الحالة
              </th>

              <th style="padding:15px 10px;">
                الإجراءات
              </th>
            </tr>
          </thead>

          <tbody>
            <tr
              v-for="order in filteredOrders"
              :key="order.id"
              style="
                border-bottom:1px solid #334155;
              "
            >
              <td style="padding:15px 10px;">
                <div style="font-weight:bold;">
                  {{ order.name }}
                </div>

                <div
                  style="
                    font-size:12px;
                    color:#64748b;
                  "
                >
                  📱 {{ order.phone }}
                </div>

                <div
                  style="
                    font-size:12px;
                    color:#64748b;
                  "
                >
                  🎮 {{ order.device }}
                </div>

                <div
                  style="
                    font-size:12px;
                    color:#94a3b8;
                  "
                >
                  🔧 {{ order.issue }}
                </div>
              </td>

              <td
                style="
                  padding:15px 10px;
                  color:#22d3ee;
                  font-weight:bold;
                "
              >
                {{ order.price }} ج.م
              </td>

              <td style="padding:15px 10px;">
                <select
                  :value="order.status || 'قيد الانتظار'"
                  @change="updateStatus(order.id, $event.target.value)"
                  style="
                    background:#0f172a;
                    color:white;
                    border:1px solid #334155;
                    padding:5px;
                    border-radius:5px;
                    font-size:12px;
                  "
                >
                  <option value="قيد الانتظار">
                    ⏳ قيد الانتظار
                  </option>

                  <option value="جاري الإصلاح">
                    🔧 جاري الإصلاح
                  </option>

                  <option value="تم التصليح">
                    ✅ تم التصليح
                  </option>

                  <option value="تم التسليم">
                    💰 تم التسليم
                  </option>
                </select>
              </td>

              <td
                style="
                  padding:15px 10px;
                  text-align:center;
                "
              >
                <button
                  @click="sendWhatsApp(order)"
                  style="
                    background:#25D366;
                    color:white;
                    border:none;
                    padding:8px 10px;
                    border-radius:6px;
                    cursor:pointer;
                    margin-left:5px;
                  "
                >
                  💬
                </button>

                <button
                  @click="printReceipt(order)"
                  style="
                    background:#0ea5e9;
                    color:white;
                    border:none;
                    padding:8px 10px;
                    border-radius:6px;
                    cursor:pointer;
                    margin-left:5px;
                  "
                >
                  🖨️
                </button>

                <button
                  @click="deleteOrder(order.id)"
                  style="
                    background:#ef4444;
                    color:white;
                    border:none;
                    padding:8px 10px;
                    border-radius:6px;
                    cursor:pointer;
                  "
                >
                  🗑️
                </button>
              </td>

            </tr>
          </tbody>
        </table>

      </section>

    </div>
  </div>
</template>