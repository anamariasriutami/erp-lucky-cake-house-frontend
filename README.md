# ERP PT Lucky Cake House: Frontend

Frontend sistem ERP PT Lucky Cake House (Tugas Besar ERP IF7607).
Dibuat dengan **React + TypeScript + Vite + Tailwind CSS**.

## Modul

| Modul | Halaman |
| --- | --- |
| Manufacturing | Products, Materials, Bills of Materials, Manufacturing Orders |
| Purchase | Vendors, Requests for Quotation, Purchase Orders, Vendor Bills |
| Sales | Customers, Quotations, Sales Orders, Deliveries |
| Invoicing | Overview (Rekap Invoicing), Customer Invoices, Vendor Bills |

## Mode Data

Frontend ini punya **2 mode**, diatur di file `.env` (salin dari `.env.example`):

| Mode | Isi `.env` | Data disimpan di | Kapan dipakai |
| --- | --- | --- | --- |
| Prototype | `VITE_DATA_MODE=prototype` | Browser (`src/lib/prototypeDb.ts`) | Tanpa backend |
| API | `VITE_DATA_MODE=api` | Backend Laravel + MySQL | Sistem akhir |

Kalau file `.env` tidak ada, mode yang dipakai adalah **prototype**.
Semua halaman memanggil `src/lib/api.ts`. File itu yang memilih: ke `prototypeDb.ts` atau ke backend Laravel.

## Cara Menjalankan

1. Buka terminal di folder ini, lalu jalankan:

   ```
   npm install
   copy .env.example .env
   npm run dev
   ```

   Untuk mode API, backend Laravel harus sudah jalan (`php artisan serve`).

2. Buka `http://localhost:5173` di browser.
   - `http://localhost:5173/`: aplikasi tampil di dalam **bingkai laptop**
   - `http://localhost:5173/?mode=app`: aplikasi **layar penuh**

Kalau isi `.env` diubah, hentikan `npm run dev` (Ctrl + C) lalu jalankan lagi.

## Struktur Folder

```
src/
  main.tsx              titik awal: pilih bingkai laptop atau layar penuh
  App.tsx               daftar alamat halaman (route)
  index.css             Tailwind + warna tema
  assets/               foto produk
  lib/
    api.ts              semua pemanggilan data (ke prototypeDb atau ke Laravel)
    prototypeDb.ts      database tiruan untuk mode prototype
    types.ts            bentuk data (nama field = nama kolom tabel di ERD)
    format.ts           format rupiah, tanggal, hitung pajak
    hooks.ts            useLoad (ambil data saat halaman dibuka)
  components/
    DeviceFrame.tsx     bingkai laptop (aplikasi dimuat lewat iframe 1440 x 900)
    Layout.tsx          sidebar + header + zoom otomatis
    ListPage.tsx        halaman daftar: New, Search, Filter, baris TOTAL
    FormBar.tsx         tombol Discard / Delete / Save di bawah form
    PrintModal.tsx      preview dokumen cetak (Print / Save as PDF)
    ui.tsx              Input, Select, Icon, Badge, StatusBar, dll.
  pages/
    Products.tsx, Materials.tsx, Boms.tsx, ManufacturingOrders.tsx   (Manufacturing)
    Vendors.tsx, Purchase.tsx, Bills.tsx                             (Purchase)
    Customers.tsx, Sales.tsx, Deliveries.tsx, Invoices.tsx           (Sales)
    Invoicing.tsx                                                    (Invoicing)
```

## Halaman

| Menu | Alamat | Fitur |
| --- | --- | --- |
| Products | /products | lihat, tambah, edit, hapus, upload gambar |
| Materials | /materials | lihat, tambah, edit, hapus, upload gambar |
| Bills of Materials | /boms | lihat, tambah, edit, hapus |
| Manufacturing Orders | /manufacturing-orders | Mark as ToDo, Check Availability, Produce, Mark as Done, Print |
| Vendors | /vendors | lihat, tambah, edit, hapus, upload gambar |
| Requests for Quotation | /rfq | Save, Send by Email, Confirm Order, Print RFQ/PO |
| Purchase Orders | /purchase-orders | Receive, Create Bill |
| Vendor Bills | /bills | Save, Post, Register Payment, Validate |
| Customers | /customers | lihat, tambah, edit, hapus |
| Quotations | /quotations | New, Save, Confirm |
| Sales Orders | /sales-orders | Create Invoice, smart button Delivery dan Invoice |
| Deliveries | /deliveries | Validate (On Hand berkurang) |
| Invoicing: Overview | /invoicing | kartu ringkasan, Rekap per Bulan |
| Invoicing: Customer Invoices | /invoicing/customer-invoices | filter Paid / Not Paid, baris TOTAL, Pay |
| Invoicing: Vendor Bills | /invoicing/vendor-bills | filter Paid / Not Paid, baris TOTAL, Pay |
