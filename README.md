<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>তুলা অর্ডার ফর্ম - LBAST</title>
  <style>
    body {
      font-family: "Noto Sans Bengali", sans-serif;
      background: #f0f2f5;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 10px;
    }

    .order-card {
      background: #fff;
      border-radius: 18px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.12);
      padding: 30px 25px;
      width: 100%;
      max-width: 480px;
      transition: transform 0.3s ease;
    }

    .order-card:hover {
      transform: translateY(-5px);
    }

    h2 {
      text-align: center;
      color: #b20000;
      margin-bottom: 25px;
      font-size: 26px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-bottom: 20px;
    }

    th, td {
      padding: 10px;
      text-align: left;
      font-size: 16px;
    }

    th {
      background-color: #b20000;
      color: #fff;
      border-radius: 8px;
    }

    td select, td input[type="number"], td input[type="text"] {
      width: 100%;
      padding: 6px 8px;
      border-radius: 6px;
      border: 1px solid #ccc;
      font-size: 15px;
      box-sizing: border-box;
    }

    td input[type="number"]:focus, td select:focus, td input[type="text"]:focus {
      border-color: #b20000;
      outline: none;
    }

    .total-price {
      font-weight: 600;
      font-size: 18px;
      color: #b20000;
      text-align: right;
      margin-top: 5px;
    }

    button {
      width: 100%;
      padding: 12px;
      background-color: #b20000;
      color: #fff;
      font-size: 18px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
      font-weight: 600;
      transition: background-color 0.3s ease;
      margin-top: 15px;
    }

    button:hover {
      background-color: #800000;
    }

    .note {
      font-size: 14px;
      margin-top: 10px;
      color: #555;
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="order-card">
    <h2>আপনার তুলার অর্ডার দিন</h2>

    <table>
      <tr>
        <th>বিষয়</th>
        <th>আপডেট করুন</th>
      </tr>
      <tr>
        <td>তুলার ধরন</td>
        <td>
          <select id="cottonType">
            <option value="লাইং সুপার">লাইং সুপার</option>
            <option value="হাইসুপার">হাইসুপার</option>
            <option value="কালার সুপার">কালার সুপার</option>
            <option value="বেডিং তুলা">বেডিং তুলা</option>
            <option value="অন্যান্য">অন্যান্য</option>
          </select>
        </td>
      </tr>
      <tr>
        <td>রেট (প্রতি কেজি)</td>
        <td><input type="number" id="rate" min="1" max="100" value="60" oninput="updateTotal()"></td>
      </tr>
      <tr>
        <td>কত কেজি</td>
        <td><input type="number" id="quantity" min="1" value="1" oninput="updateTotal()"></td>
      </tr>
      <tr>
        <td>আপনার নাম</td>
        <td><input type="text" id="name" placeholder="আপনার নাম লিখুন"></td>
      </tr>
      <tr>
        <td>মোট মূল্য</td>
        <td class="total-price" id="totalPrice">60 টাকা</td>
      </tr>
    </table>

    <button onclick="sendOrder()">অর্ডার পাঠান</button>
    <p class="note">অর্ডার সরাসরি WhatsApp-এ যাবে: ০১৬১৩২৫০১৮৬ (সকাল ৮-র থেকে রাত ১১)</p>
  </div>

  <script>
    function updateTotal() {
      const rate = parseInt(document.getElementById('rate').value) || 0;
      const quantity = parseInt(document.getElementById('quantity').value) || 0;
      const total = rate * quantity;
      document.getElementById('totalPrice').textContent = `${total} টাকা`;
    }

    function sendOrder() {
      const cottonType = document.getElementById('cottonType').value;
      const rate = document.getElementById('rate').value;
      const quantity = document.getElementById('quantity').value;
      const name = document.getElementById('name').value || "অজানা";
      const total = rate * quantity;

      const message = `নমস্কার, আমি ${name}।\nআমার অর্ডার:\n- তুলার ধরন: ${cottonType}\n- প্রতি কেজির রেট: ${rate}\n- মোট কেজি: ${quantity}\n- মোট মূল্য: ${total} টাকা\nদয়া করে যোগাযোগ করুন।`;

      const whatsappNumber = "8801613250186";
      const url = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}`;
      window.open(url, "_blank");
    }

    // পেজ লোড হলে মোট মূল্য আপডেট
    updateTotal();
  </script>
</body>
</html>
