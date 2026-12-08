# reCAPTCHA Enterprise Deployment Checklist

## ✅ What's Been Done

### 1. **Frontend Setup** ✅
- [x] reCAPTCHA Enterprise site key added to `lib/main.dart` (line 156)
- [x] reCAPTCHA Enterprise script added to `web/index.html`
- [x] JavaScript bridge functions added (`executeRecaptcha`, `verifyRecaptchaToken`)

### 2. **Backend Setup** ✅
- [x] New Firebase Function `verifyRecaptchaToken` added to `firebase_functions/functions/index.js`
- [x] reCAPTCHA Enterprise library added to `package.json` (`@google-cloud/recaptcha-enterprise`)
- [x] Score thresholds configured:
  - Score ≥ 0.7 → Allow direct payment
  - Score 0.5-0.7 → Allow with extra verification (OTP/3D Secure)
  - Score < 0.5 → Block payment

### 3. **Google Cloud Configuration** ✅
- [x] reCAPTCHA Enterprise key created: `6LeTGj8uAAAAAKEUHEOGhE6YWeWGQMxmYr6O1xJq`
- [x] Key type: Enterprise (non-WAF)
- [x] Domains registered: wheels.vervestrideal.com, localhost, vaultwheels.web.app

---

## 🔄 Deployment Steps

### Step 1: Install Dependencies
```bash
cd firebase_functions/functions
npm install
```

### Step 2: Deploy Firebase Functions
```bash
firebase deploy --only functions
```

### Step 3: Verify Deployment
```bash
firebase functions:log
```

### Step 4: Test in Development
1. Run your Flutter web app locally
2. Open browser DevTools Console
3. Test reCAPTCHA execution:
   ```javascript
   await executeRecaptcha('checkout')
   ```
4. Should return a token

### Step 5: Test End-to-End
1. Initiate checkout flow
2. Verify reCAPTCHA token is generated
3. Check backend verification response
4. Confirm payment decision (allowed/blocked/requires-verification)

---

## 🛠️ Remaining Configuration

### **Google Cloud API Enablement** ⚠️
You may need to enable the reCAPTCHA Enterprise API:

```bash
gcloud services enable recaptchaenterprise.googleapis.com --project=quickohunt-app
```

### **Service Account Permissions** ⚠️
Ensure your Firebase Functions service account has the role:
- `roles/recaptchaenterprise.agent`

To check/assign:
```bash
gcloud projects get-iam-policy quickohunt-app
gcloud projects add-iam-policy-binding quickohunt-app \
  --member=serviceAccount:quickohunt-app@appspot.gserviceaccount.com \
  --role=roles/recaptchaenterprise.agent
```

---

## 📊 Monitoring

### Check reCAPTCHA Activity
1. Go to Google Cloud Console
2. Security > Fraud Defense > Keys > wheels
3. Click Overview tab
4. Wait a few minutes after first requests
5. You'll see assessment scores and patterns

### Monitor Function Logs
```bash
firebase functions:log --follow
```

### Common Error Responses

**"Invalid reCAPTCHA token"**
- Token expired (older than 2 minutes)
- Wrong site key
- Token already used

**"Action mismatch"**
- Frontend action != Backend action
- Both must be 'checkout'

**"PERMISSION_DENIED"**
- API not enabled
- Service account lacks permissions
- Check Firebase Functions logs

---

## 🚀 Production Checklist

Before going live:

- [ ] Firebase Functions deployed and tested
- [ ] reCAPTCHA Enterprise API enabled
- [ ] Service account has proper permissions
- [ ] Frontend reCAPTCHA script loading correctly
- [ ] Backend verification function responding correctly
- [ ] Score thresholds tuned to your risk tolerance
- [ ] Extra verification (OTP/3D Secure) flow implemented in Dart
- [ ] Error handling for network failures
- [ ] Logging configured for auditing
- [ ] Rate limiting enabled on function (optional)

---

## 📋 Integration Checklist for Dart Frontend

Before calling payment, your Dart code should:

```dart
// 1. Execute reCAPTCHA
final token = await executeRecaptcha('checkout');

// 2. Verify token with backend
final verification = await verifyRecaptchaToken(token);

// 3. Check response
if (!verification['verified']) {
  // Show error
  return;
}

// 4. Check payment decision
if (verification['paymentDecision'] == 'blocked') {
  // Show error
  return;
}

// 5. If requires extra verification
if (verification['requiresExtraVerification']) {
  // Show OTP or 3D Secure screen
  await showExtraVerification();
}

// 6. Proceed with Razorpay
await openRazorpay();
```

---

## 🔐 Security Reminders

✅ **Site key is public** - safe to commit to repo  
✅ **Never put API keys in frontend code**  
✅ **Always verify tokens on backend**  
✅ **Never trust frontend score alone**  
✅ **Use Firebase Admin SDK** - no API key needed on backend  
✅ **Store secrets in Firebase Secret Manager** for sensitive keys  

---

## 📚 Resources

- [reCAPTCHA Enterprise Docs](https://cloud.google.com/recaptcha-enterprise/docs)
- [Payment Fraud Prevention Guide](https://cloud.google.com/recaptcha-enterprise/docs/guides/payment-fraud-prevention)
- [Firebase Functions Documentation](https://firebase.google.com/docs/functions)
- [Integration Guide](./RECAPTCHA_INTEGRATION.md)

---

## ❓ Support

If you encounter issues:

1. Check Firebase Functions logs: `firebase functions:log`
2. Check browser console for frontend errors
3. Verify API is enabled: `gcloud services list --enabled`
4. Verify service account permissions: `gcloud projects get-iam-policy`
5. Check reCAPTCHA Overview for assessment data
