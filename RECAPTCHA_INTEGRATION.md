# reCAPTCHA Enterprise Integration Guide

## Overview
This document explains how reCAPTCHA Enterprise is integrated into your payment system for fraud protection.

## Configuration

### reCAPTCHA Enterprise Key
- **Site Key:** `6LeTGj8uAAAAAKEUHEOGhE6YWeWGQMxmYr6O1xJq`
- **Project:** quickohunt-app
- **Type:** Enterprise (non-WAF)
- **Status:** ✅ Active and deployed

## Frontend Integration (Dart/Flutter Web)

### 1. Load reCAPTCHA Script
The reCAPTCHA Enterprise script is loaded in `web/index.html`:
```html
<script src="https://www.google.com/recaptcha/enterprise.js?render=6LeTGj8uAAAAAKEUHEOGhE6YWeWGQMxmYr6O1xJq"></script>
```

### 2. Execute Token in Dart
In your payment initiation code (before calling Razorpay), execute reCAPTCHA:

```dart
import 'dart:js' as js;
import 'dart:convert';

Future<String?> _executeRecaptcha(String action = 'checkout') async {
  try {
    final result = await js.context.callMethod('executeRecaptcha', [action]);
    final response = jsonDecode(result);
    
    if (response['success']) {
      return response['token'];
    } else {
      print('❌ reCAPTCHA execution failed: ${response['error']}');
      return null;
    }
  } catch (e) {
    print('❌ Error executing reCAPTCHA: $e');
    return null;
  }
}
```

### 3. Verify Token with Backend
After getting the token, send it to your backend:

```dart
Future<Map<String, dynamic>> _verifyRecaptchaToken(String token) async {
  try {
    final result = await js.context.callMethod('verifyRecaptchaToken', [token, 'checkout']);
    final response = jsonDecode(result);
    
    return response;
  } catch (e) {
    print('❌ Error verifying reCAPTCHA: $e');
    return {
      'verified': false,
      'paymentDecision': 'blocked',
      'error': e.toString(),
    };
  }
}
```

### 4. Complete Checkout Flow

```dart
Future<void> initiateCheckout() async {
  try {
    // Step 1: Execute reCAPTCHA
    final token = await _executeRecaptcha('checkout');
    if (token == null) {
      _showError('reCAPTCHA failed. Try again.');
      return;
    }

    // Step 2: Verify token with backend
    final verification = await _verifyRecaptchaToken(token);
    
    if (!verification['verified']) {
      _showError(verification['message'] ?? 'reCAPTCHA verification failed');
      return;
    }

    final paymentDecision = verification['paymentDecision']; // 'allowed', 'blocked'
    final score = verification['score']; // 0.0 - 1.0
    final requiresExtraVerification = verification['requiresExtraVerification'] ?? false;

    print('✅ reCAPTCHA Score: ${(score * 100).toFixed(0)}%');

    if (paymentDecision == 'blocked') {
      _showError('Payment blocked due to suspicious activity. Please try again later.');
      return;
    }

    if (requiresExtraVerification) {
      // Show OTP or 3D Secure verification
      await _showExtraVerification();
    }

    // Step 3: Proceed with Razorpay payment
    await _initiateRazorpayPayment();
  } catch (e) {
    _showError('Checkout error: $e');
  }
}
```

## Backend Integration (Firebase Functions)

### 1. Function Endpoint
**Endpoint:** `verifyRecaptchaToken`  
**URL:** `https://us-central1-quickohunt-app.cloudfunctions.net/verifyRecaptchaToken`  
**Method:** POST

### 2. Request Format
```json
{
  "token": "reCAPTCHA token from frontend",
  "action": "checkout"
}
```

### 3. Response Format
```json
{
  "verified": true,
  "score": 0.85,
  "reasons": [],
  "paymentDecision": "allowed",
  "requiresExtraVerification": false,
  "message": "reCAPTCHA score: 85%. Payment authorized."
}
```

### 4. Score Thresholds
- **Score ≥ 0.7:** Direct payment allowed
- **Score 0.5 - 0.7:** Payment allowed but requires extra verification (OTP, 3D Secure)
- **Score < 0.5:** Payment blocked

### 5. Backend Implementation
The verification function in `firebase_functions/functions/index.js`:
- Receives reCAPTCHA token from frontend
- Calls `createAssessment()` API with the token
- Validates token signature and action
- Returns risk score and payment decision
- Never performs payment without backend verification

## Security Checklist

✅ **Frontend Protection:**
- reCAPTCHA script loaded from official Google domain
- Token requested on user action (checkout)
- Token sent to backend for verification

✅ **Backend Protection:**
- Token verified using Firebase Admin SDK
- Action type validated (must match 'checkout')
- Risk score checked before payment processing
- Never trust frontend score alone

✅ **Payment Flow:**
- reCAPTCHA verification happens BEFORE Razorpay
- Payment only processed after backend verification
- Extra verification required for suspicious transactions

✅ **Secret Management:**
- Site key is public (safe to embed in code)
- Backend uses service account (no API key needed)
- Sensitive keys stored in Firebase Secret Manager

## Monitoring

### Check reCAPTCHA Overview
1. Go to Google Cloud Console
2. Navigate to Security → Fraud Defense → Keys
3. Click on "wheels" key
4. View Overview tab to see:
   - Total assessments
   - Risk/Safe breakdown
   - Activity patterns

### Common Issues

**Issue:** "reCAPTCHA not loaded"
- **Fix:** Check script tag is in `<head>` with correct site key
- **Fix:** Check browser console for CORS errors

**Issue:** "Invalid token"
- **Fix:** Ensure token is used within 2 minutes of creation
- **Fix:** Verify site key matches between frontend and backend

**Issue:** "Action mismatch"
- **Fix:** Ensure action in frontend execute() matches action in backend verify
- **Fix:** Both should be 'checkout'

**Issue:** "PERMISSION_DENIED"
- **Fix:** Enable reCAPTCHA Enterprise API in Cloud Console
- **Fix:** Grant reCAPTCHA Enterprise Agent role to Firebase Functions service account

## Setup Requirements Met

✅ Site key created and deployed  
✅ Frontend script added to web/index.html  
✅ Frontend bridge functions (executeRecaptcha, verifyRecaptchaToken)  
✅ Backend verification function (verifyRecaptchaToken)  
✅ Score thresholds configured (0.7, 0.5, 0.0)  
✅ Extra verification flow implemented  
✅ Security headers and CORS configured  

## Next Steps

1. **Deploy Backend:**
   ```bash
   cd firebase_functions/functions
   npm install
   firebase deploy --only functions
   ```

2. **Test Frontend:**
   - Open browser DevTools Console
   - Execute: `await executeRecaptcha('checkout')`
   - Verify token is generated

3. **End-to-End Test:**
   - Complete checkout flow
   - Monitor Firebase Logs
   - Check reCAPTCHA Overview for score data

4. **Monitor in Production:**
   - Regular checks of reCAPTCHA scores
   - Adjust thresholds if needed
   - Review security logs

## References

- [reCAPTCHA Enterprise Documentation](https://cloud.google.com/recaptcha-enterprise/docs)
- [Firebase Functions Guide](https://firebase.google.com/docs/functions)
- [Payment Security Best Practices](https://cloud.google.com/recaptcha-enterprise/docs/guides/payment-fraud-prevention)
