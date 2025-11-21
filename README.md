// React App with Separated Interfaces + Order Details + Print Function
// Pages:
// 1. Pharmacy Login Page
// 2. Admin Upload Page
// 3. Orders Page (Separate) + Modal for Order Details + Print Button

import React, { useState } from "react";
import { BrowserRouter as Router, Routes, Route, Link } from "react-router-dom";

function App() {
  return (
    <Router>
      <div className="min-h-screen bg-gray-100 p-6" dir="rtl">
        <nav className="bg-white shadow-md rounded-xl p-4 flex gap-4 text-lg">
          <Link to="/login" className="hover:text-emerald-600">واجهة الدخول</Link>
          <Link to="/admin" className="hover:text-emerald-600">إدارة المتجر</Link>
          <Link to="/orders" className="hover:text-emerald-600">الطلبات</Link>
        </nav>

        <div className="mt-6">
          <Routes>
            <Route path="/login" element={<LoginPage />} />
            <Route path="/admin" element={<AdminPage />} />
            <Route path="/orders" element={<OrdersPage />} />
          </Routes>
        </div>
      </div>
    </Router>
  );
}

//------------------------------------------------------------
// 1. Pharmacy Login Page
//------------------------------------------------------------
function LoginPage() {
  return (
    <div className="max-w-lg mx-auto bg-white p-8 rounded-2xl shadow-md">
      <h2 className="text-2xl font-bold mb-4 text-center">دخول الصيدليات</h2>

      <input type="text" placeholder="اسم الصيدلية" className="w-full border rounded-xl p-3 mb-3" />
      <input type="text" placeholder="رقم الهاتف" className="w-full border rounded-xl p-3 mb-3" />
      <input type="password" placeholder="كلمة المرور" className="w-full border rounded-xl p-3 mb-4" />

      <button className="w-full bg-emerald-500 text-white py-3 rounded-xl text-lg">تسجيل الدخول</button>

      <p className="mt-4 text-center text-sm text-gray-600">ليس لديك حساب؟ اشترك الآن</p>
      <button className="w-full border py-3 rounded-xl mt-2">إنشاء حساب جديد</button>
    </div>
  );
}

//------------------------------------------------------------
// 2. Admin Upload Page (Upload Products)
//------------------------------------------------------------
function AdminPage() {
  return (
    <div className="max-w-3xl mx-auto bg-white p-8 rounded-2xl shadow-md">
      <h2 className="text-2xl font-bold mb-4 text-center">إدارة المنتجات</h2>

      <input type="text" placeholder="اسم المنتج" className="w-full border rounded-xl p-3 mb-3" />
      <input type="number" placeholder="السعر" className="w-full border rounded-xl p-3 mb-3" />
      <input type="number" placeholder="الكمية" className="w-full border rounded-xl p-3 mb-3" />
      <input type="text" placeholder="التصنيف" className="w-full border rounded-xl p-3 mb-3" />

      <label className="block mb-3">صورة المنتج:</label>
      <input type="file" className="w-full border rounded-xl p-3 mb-4" />

      <textarea placeholder="الوصف" className="w-full border rounded-xl p-3 mb-4" rows="4"></textarea>

      <button className="w-full bg-emerald-500 text-white py-3 rounded-xl text-lg">رفع المنتج</button>
    </div>
  );
}

//------------------------------------------------------------
// 3. Orders Page + Order Details Modal + Print
//------------------------------------------------------------
function OrdersPage() {
  const orders = [
    {
      id: 1,
      pharmacy: "صيدلية الشفاء",
      items: [
        { name: "باراسيتامول", qty: 2, price: 2500 },
        { name: "أوجمنتين", qty: 1, price: 12000 }
      ],
      total: 17000,
      status: "قيد المعالجة"
    },
    {
      id: 2,
      pharmacy: "صيدلية بغداد",
      items: [
        { name: "كمامات طبية", qty: 5, price: 3500 }
      ],
      total: 17500,
      status: "مكتمل"
    }
  ];

  const [selected, setSelected] = useState(null);

  function printOrder() {
    window.print();
  }

  return (
    <div className="max-w-3xl mx-auto bg-white p-8 rounded-2xl shadow-md">
      <h2 className="text-2xl font-bold mb-4 text-center">طلبات الصيدليات</h2>

      <div className="space-y-4">
        {orders.map((o) => (
          <div key={o.id} className="border p-4 rounded-xl flex justify-between items-center cursor-pointer" onClick={() => setSelected(o)}>
            <div>
              <p className="font-bold">{o.pharmacy}</p>
              <p className="text-sm text-gray-600">عدد المواد: {o.items.length}</p>
            </div>
            <p className="font-bold text-emerald-600">{o.total} د.ع</p>
          </div>
        ))}
      </div>

      {selected && (
        <div className="fixed inset-0 bg-black/40 flex items-center justify-center p-4">
          <div className="bg-white rounded-2xl p-6 w-full max-w-xl shadow-xl">
            <h3 className="text-xl font-bold mb-2">تفاصيل الطلب</h3>

            <p className="mb-2 font-semibold">الصيدلية: {selected.pharmacy}</p>
            <p className="mb-4 text-gray-600">حالة الطلب: {selected.status}</p>

            <div className="border rounded-xl p-3 mb-4">
              {selected.items.map((i, index) => (
                <div key={index} className="flex justify-between border-b py-2">
                  <span>{i.name} × {i.qty}</span>
                  <span>{i.price * i.qty} د.ع</span>
                </div>
              ))}
            </div>

            <p className="text-lg font-bold text-emerald-600 mb-4">المجموع: {selected.total} د.ع</p>

            <div className="flex gap-3">
              <button onClick={printOrder} className="flex-1 bg-emerald-500 text-white py-3 rounded-xl">طباعة الطلب</button>
              <button onClick={() => setSelected(null)} className="flex-1 border py-3 rounded-xl">إغلاق</button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

export default App;
