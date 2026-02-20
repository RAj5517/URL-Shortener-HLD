# URL Shortener – Requirements

This document defines the functional and non-functional requirements for designing a URL Shortener system.

The goal is to clearly understand **what we are building** before discussing **how we build it**.

---

# 1️⃣ Functional Requirements

These define what the system must do.

### 1.1 Create Short URL

Users should be able to:

- Provide a long URL
- Receive a unique short URL

Example:

Input:
```
https://www.example.com/blog/system-design-url-shortener
```

Output:
```
https://short.ly/abc123
```

---

### 1.2 Redirect to Original URL

When a user visits a short URL:

- The system should redirect them to the original long URL.
- Redirection should use HTTP 302 by default.

---

### 1.3 Optional Custom Alias

Users may optionally:

- Provide a custom short alias
- If available, system should assign it

Example:

```
short.ly/interview
```

If alias already exists → return error.

---

### 1.4 Optional Expiration Time

Users may optionally:

- Specify expiration timestamp

After expiration:

- Redirect should fail
- System should return appropriate error

---

# 2️⃣ Non-Functional Requirements

These define the quality attributes of the system.

---

## 2.1 Low Latency Redirects

- Redirect should feel instant to user.
- Target: < 200ms perceived latency.

Reason:
Redirect is user-facing and part of page navigation.

---

## 2.2 High Availability

- System should remain available even during failures.
- Downtime must be minimized.

We prioritize availability over strong consistency.

---

## 2.3 Scalability

System should support:

- 100 million daily active users
- 500+ million redirects per day
- 1+ billion stored URLs

System must scale horizontally.

---

## 2.4 Uniqueness of Short Codes

- Each short code must map to exactly one long URL.
- No collisions allowed.

---

## 2.5 Durability

- Once created, short URLs must not be lost.
- Data must survive server restarts.

---

## 2.6 Eventual Consistency

Strong consistency is NOT required.

Reason:
If short URL takes a few seconds to propagate globally,
system remains acceptable.

We choose:
Availability > Strong Consistency

---

# 3️⃣ Out of Scope (For This Design)

The following are intentionally excluded for simplicity:

- Analytics dashboard
- Click tracking metrics
- Abuse detection
- Spam filtering
- Authentication system
- Rate limiting per user

These can be added in future iterations.

---

# 4️⃣ Constraints & Assumptions

- Average long URL length ≈ 100 bytes
- Short code length: 6–8 characters (Base62)
- 1 billion total URLs stored
- Peak traffic significantly higher than average

---

# Summary

The system must:

✔ Create short URLs  
✔ Redirect quickly  
✔ Ensure uniqueness  
✔ Handle massive read traffic  
✔ Remain highly available  

This document defines the target behavior.

The next step is designing architecture to satisfy these requirements.
