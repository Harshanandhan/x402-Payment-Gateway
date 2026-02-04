# X402 Payment Gateway - Quick Start Guide

Get your payment gateway up and running in 5 minutes!

## 📦 What's Included

- ✅ Full REST API with payment processing
- ✅ Beautiful React frontend with dashboard
- ✅ Transaction history and analytics
- ✅ Multiple payment methods (Card, UPI)
- ✅ Test cards for development
- ✅ Complete API documentation

## 🚀 Quick Start

### Step 1: Clone the Repository

```bash
git clone https://github.com/Harshanandhan/x402-Payment-Gateway.git
cd x402-Payment-Gateway
```

### Step 2: Setup Backend

```bash
cd backend
npm install
cp .env.example .env
npm start
```

The backend will start on `http://localhost:3000`

### Step 3: Setup Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm start
```

The frontend will start on `http://localhost:5173`

### Step 4: Test the Payment Gateway

1. Open your browser to `http://localhost:5173`
2. Click on "Make Payment" tab
3. Fill in the payment details:
   - Amount: `100`
   - Name: `John Doe`
   - Email: `john@example.com`
4. Click "Continue to Payment"
5. Use test card: `4242 4242 4242 4242`
6. Expiry: Any future date (e.g., `12/2025`)
7. CVV: Any 3 digits (e.g., `123`)
8. Click "Pay"

🎉 **Success!** Your payment is processed.

## 📚 Features Overview

### Payment Form
- Multi-step payment process
- Card and UPI payment methods
- Real-time validation
- Test mode with test cards

### Transaction History
- View all transactions
- Filter and search
- Transaction details
- Refund information

### Dashboard
- Payment statistics
- Success/failure rates
- Revenue tracking
- Visual analytics

## 🧪 Test Cards

| Card Number | Result |
|------------|--------|
| 4242 4242 4242 4242 | ✅ Success |
| 4000 0000 0000 0002 | ❌ Declined |
| 4000 0000 0000 9995 | ❌ Insufficient Funds |

## 📖 API Endpoints

### Initialize Payment
```bash
POST http://localhost:3000/api/v1/payments/initialize
```

### Process Payment
```bash
POST http://localhost:3000/api/v1/payments/process
```

### Get Transaction Status
```bash
GET http://localhost:3000/api/v1/payments/status/:transaction_id
```

### Get Transaction History
```bash
GET http://localhost:3000/api/v1/payments/history
```

See [API_DOCUMENTATION.md](API_DOCUMENTATION.md) for detailed API docs.

## 🔧 Configuration

### Backend Environment Variables

Edit `backend/.env`:

```env
PORT=3000
NODE_ENV=development
JWT_SECRET=your_secret_key
GATEWAY_MODE=test
```

### Frontend Configuration

The frontend automatically proxies to the backend. No configuration needed!

## 🐛 Troubleshooting

### Backend won't start?
- Check if port 3000 is available
- Ensure Node.js v14+ is installed
- Run `npm install` again

### Frontend won't start?
- Check if port 5173 is available
- Clear npm cache: `npm cache clean --force`
- Delete `node_modules` and run `npm install`

### CORS errors?
- Ensure backend is running on port 3000
- Check the proxy configuration in `frontend/vite.config.js`

## 📝 Next Steps

1. **Read the Documentation**
   - [README.md](README.md) - Full project overview
   - [API_DOCUMENTATION.md](API_DOCUMENTATION.md) - API reference
   - [CONTRIBUTING.md](CONTRIBUTING.md) - Contribution guide

2. **Explore the Code**
   - Check out the backend controllers
   - Review the React components
   - Understand the payment flow

3. **Customize**
   - Add your branding
   - Implement additional payment methods
   - Add authentication
   - Connect to a real database

4. **Deploy**
   - Deploy backend to Heroku/Railway
   - Deploy frontend to Vercel/Netlify
   - Set up environment variables
   - Enable HTTPS

## 🤝 Need Help?

- 📫 Create an issue on GitHub
- 💬 Check existing discussions
- 📖 Read the full documentation

## 🎯 Common Use Cases

### Accept a Payment
```javascript
// Initialize payment
const payment = await fetch('/api/v1/payments/initialize', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    amount: 1000,
    currency: 'USD',
    customer: {
      name: 'John Doe',
      email: 'john@example.com'
    }
  })
});

// Process with card
const result = await fetch('/api/v1/payments/process', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    transaction_id: payment.transaction_id,
    payment_method: 'card',
    card_details: {
      number: '4242424242424242',
      expiry_month: '12',
      expiry_year: '2025',
      cvv: '123'
    }
  })
});
```

### Process a Refund
```javascript
const refund = await fetch('/api/v1/payments/refund', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    transaction_id: 'txn_123abc',
    amount: 1000,
    reason: 'Customer request'
  })
});
```

## ⚡ Pro Tips

1. **Use Test Mode First** - Always test with test cards before going live
2. **Monitor Transactions** - Regularly check the dashboard for insights
3. **Handle Errors** - Implement proper error handling in production
4. **Secure Your API** - Add authentication before deploying
5. **Log Everything** - Keep detailed logs for debugging

## 🔐 Security Notes

This is a **demo application** for educational purposes:

- ⚠️ No authentication implemented
- ⚠️ Using in-memory storage (data resets on restart)
- ⚠️ Test mode only - not production ready

For production use:
- ✅ Implement proper authentication (JWT, OAuth)
- ✅ Use a real database (PostgreSQL, MongoDB)
- ✅ Enable HTTPS
- ✅ Add rate limiting
- ✅ Implement PCI DSS compliance
- ✅ Add proper logging and monitoring

## 📊 Project Status

- ✅ Core payment processing
- ✅ Transaction management
- ✅ Refund functionality
- ✅ Dashboard and analytics
- 🚧 Multi-currency support (coming soon)
- 🚧 Recurring payments (coming soon)
- 🚧 Advanced fraud detection (coming soon)

## 🎓 Learning Resources

- [Payment Gateway Architecture](https://stripe.com/docs/payments)
- [PCI DSS Compliance](https://www.pcisecuritystandards.org/)
- [REST API Best Practices](https://restfulapi.net/)
- [React Best Practices](https://react.dev/learn)

Happy coding! 🚀
