# Day 19 – Database & Security Fundamentals

## Topics Covered
- Brute force attacks on PINs and passwords
- Why brute force fails against real systems
- What a clicked link can reveal
- Information exposed by a browser
- Ethical hackers vs malicious hackers
- How websites get flooded with fake records
- Security best practices

---

## 1. Brute Force Attacks

A brute force attack is a method of guessing passwords or PINs by trying every possible combination until the correct one is found.

### Example
- 4-digit PIN → 0000 to 9999
- Total combinations = **10,000**

Although this seems small, real systems prevent brute force attacks using security measures.

---

## 2. Why Brute Force Usually Fails

Modern applications protect accounts using multiple layers of security.

Common protections include:

- Rate limiting
- Account lockout
- Login delays
- CAPTCHA
- Multi-factor authentication (MFA)
- Strong password hashing (bcrypt, Argon2)

Even if passwords are hashed, rate limiting is still necessary because attackers can continue sending login attempts.

---

## 3. What Happens When You Click a Link

Clicking a link does **not** reveal your exact home address.

A website can generally see:

- Your public IP address
- Approximate location (city/region)
- Browser type
- Operating system
- Device information
- Screen resolution
- Language
- Time zone

It **cannot** automatically know:

- Your exact street address
- Your room or house location
- GPS location (unless permission is granted)

---

## 4. Information Exposed by the Browser

Browsers expose some information that websites use for compatibility and analytics.

### HTML
- Page structure
- Form fields
- Metadata

### CSS
- Styling
- Responsive layouts

### JavaScript
Can access:
- Browser information
- Screen size
- Language
- Time zone
- Cookies (if permitted)
- Local storage
- User interactions

JavaScript cannot access files or sensitive system data without user permission.

---

## 5. Ethical Hackers

Ethical hackers are security professionals who test systems legally to identify vulnerabilities before attackers can exploit them.

### Responsibilities
- Find security weaknesses
- Report vulnerabilities
- Help improve security
- Work only with proper authorization

Unlike malicious hackers, ethical hackers have permission to perform testing.

---

## 6. Flooding a Website with Fake Records

Attackers can automate requests using scripts or bots to create thousands of fake records.

This is commonly done by:
- Writing automation scripts
- Sending repeated HTTP requests
- Using bots to submit forms rapidly

Websites defend against this using:
- Rate limiting
- CAPTCHA
- Email verification
- Phone verification
- Input validation
- Authentication
- Monitoring suspicious activity

---

## Key Takeaways

- Brute force means trying every possible password or PIN.
- Real systems prevent brute force using multiple security measures.
- Clicking a link reveals only limited information such as your public IP and approximate location.
- Browsers expose basic device and browser information, not private personal data.
- Ethical hackers improve security with permission.
- Automated scripts can create thousands of fake records, so websites use protective mechanisms to stop abuse.

---

## Revision

Tonight:
- Read the **Database & Security Notes PDF**
- Review all questions and answers discussed in class.