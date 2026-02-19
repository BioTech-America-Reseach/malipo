<!-- Simple payment form for your website -->
<div style="background: #1a1a1a; border: 2px solid #D4AF37; padding: 30px; border-radius: 15px; max-width: 400px;">
  <h3 style="color: #D4AF37;">KODI YA MALIPO</h3>
  <p style="color: #ccc;">Amount: TZS 10,000</p>
  <label style="color: white;">Weka namba yako ya simu:</label>
  <input type="text" id="phone" placeholder="0762xxxxxx" style="width:100%; padding:10px; margin:10px 0;">
  <button onclick="requestPayment()" style="background:#25D366; color:white; padding:15px; width:100%; border:none; border-radius:8px;">
    LIPA KWA M-PESA
  </button>
</div>

<script>
function requestPayment() {
  const phone = document.getElementById('phone').value;
  // Send to your backend (Node.js/PHP) which handles the actual M-Pesa API call
  window.location.href = `https://your-backend.com/mpesa-pay?phone=${phone}&amount=10000`;
}
</script>
