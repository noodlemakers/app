<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Order App</title>
  <style>
    :root {
  --primary: #2c7a7b;
  --primary-dark: #285e61;
  --accent: #805ad5;
  --bg: #edf2f7;
  --text: #2d3748;
  --light-text: #718096;
  --radius: 12px;
  --shadow: 0 12px 24px rgba(0, 0, 0, 0.08);
  --transition: 0.3s ease;
}
* {
  box-sizing: border-box;
}
body {
  font-family: system-ui, sans-serif;
  background: var(--bg);
  color: var(--text);
  margin: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 20px;
}
.app {
  background: white;
  width: 100%;
  max-width: 550px;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  display: flex;
  flex-direction: column;
}
header {
  background: var(--primary);
  color: white;
  text-align: center;
  padding: 24px 16px;
}
header h1 {
  margin: 0 0 6px;
  font-size: 1.8rem;
}
form {
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
label {
  font-weight: 600;
  margin-bottom: 4px;
  display: block;
}
input, textarea, select {
  width: 100%;
  padding: 12px;
  font-size: 1rem;
  border-radius: var(--radius);
  border: 2px solid #ccc;
  transition: border-color var(--transition), box-shadow var(--transition);
}
input:focus, textarea:focus, select:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(128, 90, 213, 0.2);
  outline: none;
}
.product-list {
  background: #f9f9f9;
  padding: 10px;
  border-radius: var(--radius);
  border: 1px solid #ccc;
  max-height: 300px;
  overflow-y: auto;
}
.product-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
  flex-wrap: wrap;
}
.product-item input {
  width: 60px;
  min-width: 60px;
  border-radius: var(--radius);
  border: 1.5px solid #ccc;
  padding: 6px 8px;
  font-weight: 600;
  text-align: center;
  transition: border-color var(--transition), box-shadow var(--transition);
}
.product-item input:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(128, 90, 213, 0.2);
}
.total-price {
  font-weight: bold;
  font-size: 1.2rem;
  color: var(--primary-dark);
  text-align: right;
}
.summary {
  background: #f0f0f0;
  border-radius: var(--radius);
  padding: 10px;
  font-size: 0.9rem;
  white-space: pre-wrap;
  border: 1px solid #ccc;
  min-height: 40px;
}
.warning {
  color: red;
  font-size: 0.9rem;
}
button {
  padding: 14px;
  font-size: 1.1rem;
  font-weight: bold;
  border: none;
  border-radius: var(--radius);
  cursor: pointer;
  background: var(--accent);
  color: white;
  transition: background var(--transition);
}
button:disabled {
  background: #d3bcf5;
  cursor: not-allowed;
}
button:hover:not(:disabled) {
  background: var(--primary-dark);
}
.row {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}
#confirmation {
  display: none;
  background: #f0fff4;
  border-top: 2px solid #9ae6b4;
  color: #276749;
  padding: 16px;
  text-align: center;
  font-weight: bold;
  border-radius: 0 0 var(--radius) var(--radius);
}
footer {
  text-align: center;
  padding: 16px;
  font-size: 0.85rem;
  color: var(--light-text);
}

/* ==== Out of Stock Styling ==== */
.out-of-stock {
  background: #fed7d7;       /* soft red/pink background for warning */
  color: #c53030;            /* deep red text */
  font-weight: 700;          /* bold */
  padding: 8px 12px;         /* comfy padding */
  border-radius: var(--radius);
  box-shadow: 0 2px 6px rgba(197, 54, 54, 0.3); /* subtle shadow for pop */
  font-size: 0.95rem;
  margin-top: 6px;
  text-align: center;
  user-select: none;
  transition: background 0.3s ease;
}
.out-of-stock:hover {
  background: #f56565;      /* stronger red on hover */
  color: white;
  cursor: default;
}
  </style>
</head>
<body>
  <main class="app">
    <header>
      <h1>Place Your Order</h1>
      <p>by The Noodle Makers Team</p>
    </header>
    <form id="orderForm" novalidate>
      <label for="name">Name</label>
      <input id="name" name="name" required placeholder="Full name" />

      <label for="phone">Phone</label>
      <input id="phone" name="phone" required pattern="^\d{3}[- ]?\d{3}[- ]?\d{4}$" placeholder="123-456-7890" />

      <label>Select Products & Quantity</label>
      <div id="productList" class="product-list"></div>

      <div class="total-price" id="totalPrice">Total: $0.00</div>
      <div class="summary" id="summary"><em>No items selected</em></div>
        <input type="hidden" name="summary" id="summaryField">
<input type="hidden" name="total" id="totalField">

      <label for="address">Address</label>
      <textarea id="address" name="address" required rows="3" placeholder="Must be in Naperville"></textarea>
      <div class="warning">Only Naperville, Illinois allowed</div>

      <label for="timing">Delivery Time</label>
      <select id="timing" name="timing" required>
        <option value="">Select a time</option>
        <option value="1">1 hour later</option>
        <option value="2">2 hours later</option>
        <option value="3">3 hours later</option>
        <option value="5">5 hours later</option>
        <option value="12">12 hours later</option>
      </select>
      <div class="warning">Only between 11:00 AM and 4:00 PM</div>

      <div class="row">
        <button type="submit" id="submitBtn" disabled>Submit</button>
        <button type="button" id="clearBtn">Clear</button>
      </div>
    </form>

    <div id="confirmation"></div>

    <footer>&copy;2026 Richie & The Noodle Makers Team</footer>
  </main>

<script src="https://cdn.jsdelivr.net/npm/emailjs-com@3/dist/email.min.js"></script>

<script>
/* =========================
   EMAILJS SETUP
========================= */
emailjs.init("pWingTYufjwGyU7PK"); // your public key

/* =========================
   PRODUCT / FORM ELEMENTS
========================= */
const productList = document.getElementById("productList");
const totalPrice = document.getElementById("totalPrice");
const summary = document.getElementById("summary");
const form = document.getElementById("orderForm");
const confirmation = document.getElementById("confirmation");
const submitBtn = document.getElementById("submitBtn");
const clearBtn = document.getElementById("clearBtn");

/* =========================
   PRODUCTS DATA
========================= */
const products = {
  "Used Crayons (1 only)": { price: 0.5, stock: 16 },
  "Brand New Paint": { price: 2, stock: 1 },
  "Ball": { price: 0.5, stock: 5 },
  "Eraser": { price: 0.5, stock: 5 },
  "Stencil": { price: 0.5, stock: 10 },
  "Lemonade": { price: 1, stock: 50 },
  "Orange Juice": { price: 1, stock: 50 },
  "Candy": { price: 0.1, stock: 10 },
  "Clay Pots": { price: 1, stock: 9 },
  "Scooter": { price: 15, stock: 1 },
  "Shower Scents": { price: 0.75, stock: 20 },
  "Candle": { price: 1, stock: 1 },
  "Water": { price: 0.75, stock: 50 },
  "Robert Ludlum Books": { price: 0.5, stock: 4 },
  "Airplane Toy": { price: 0.5, stock: 50 },
  "Chips": { price: 0.75, stock: 15 },
  "Popsicles": { price: 1, stock: 3 }
};

/* =========================
   RENDER PRODUCTS
========================= */
function renderProducts() {
  for (let [name, { price }] of Object.entries(products)) {
    const id = "prod-" + name.toLowerCase().replace(/\s+/g, "-");

    const item = document.createElement("div");
    item.className = "product-item";

    item.innerHTML = `
      <label for="${id}">${name} - $${price.toFixed(2)}</label>
      <input type="number" id="${id}" min="0" value="0" data-name="${name}" />
      <span class="out-of-stock" style="display:none;">Out of stock</span>
    `;

    productList.appendChild(item);
  }
}

/* =========================
   UPDATE SUMMARY + TOTAL
========================= */
function updateSummary() {
  let total = 0;
  let lines = [];
  let outOfStockExists = false;

  const inputs = productList.querySelectorAll("input");

  inputs.forEach(input => {
    const qty = parseInt(input.value) || 0;
    const name = input.dataset.name;
    const { price, stock } = products[name];
    const outOfStockSpan = input.nextElementSibling;

    if (qty > stock) {
      outOfStockSpan.style.display = "inline";
      outOfStockExists = true;
    } else {
      outOfStockSpan.style.display = "none";
    }

    if (qty > 0 && qty <= stock) {
      const subtotal = qty * price;
      total += subtotal;
      lines.push(`${name} × ${qty} = $${subtotal.toFixed(2)}`);
    }
  });

  totalPrice.textContent = `Total: $${total.toFixed(2)}`;
  summary.textContent = lines.length ? lines.join("\n") : "No items selected";

  return outOfStockExists;
}

/* =========================
   VALIDATION
========================= */
function validateForm() {
  const name = form.name.value.trim();
  const phone = form.phone.value.trim();
  const address = form.address.value.toLowerCase();
  const timing = form.timing.value;
  const timeValid = timing >= 11 && timing <= 16;
  const phoneValid = /^\d{3}[- ]?\d{3}[- ]?\d{4}$/.test(phone);
  const addressValid = address.includes("naperville");

  const inputs = [...form.querySelectorAll("input[type='number']")];
  const anyProduct = inputs.some(i => parseInt(i.value) > 0);

  const outOfStockExists = updateSummary();

  const isValid = name && phoneValid && addressValid && timeValid && anyProduct && !outOfStockExists;


  submitBtn.disabled = !isValid;
}

/* =========================
   EVENTS
========================= */
form.addEventListener("input", () => {
  confirmation.style.display = "none";
  updateSummary();
  validateForm();
});

clearBtn.addEventListener("click", () => {
  form.reset();
  updateSummary();
  validateForm();
  confirmation.style.display = "none";
});

/* =========================
   EMAILJS SUBMIT
========================= */
form.addEventListener("submit", function (e) {
  e.preventDefault();

    document.getElementById("summaryField").value = summary.textContent;
document.getElementById("totalField").value = totalPrice.textContent;

  emailjs.sendForm(
    "service_rsfzvgl",
    "template_jmfkd2w",
    this
  )
  .then(() => {
    confirmation.textContent = "✅ Order sent successfully!";
    confirmation.style.display = "block";
    submitBtn.disabled = true;
    form.reset();
    updateSummary();
  })
  .catch((error) => {
    alert("Email failed: " + error.text);
  });
});

/* =========================
   INIT
========================= */
renderProducts();
updateSummary();
validateForm();
</script>
</body>
</html>
