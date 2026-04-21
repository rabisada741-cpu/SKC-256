# 👑 सोलो किंग सिफर (SKC-256) — दुनिया का पहला पॉलीग्लॉट एन्क्रिप्शन एल्गोरिदम

[![Rust](https://img.shields.io/badge/Rust-🦀-black?logo=rust)](https://www.rust-lang.org)
[![Python](https://img.shields.io/badge/Python-🐍-blue?logo=python)](https://www.python.org)
[![Java](https://img.shields.io/badge/Java-☕-red?logo=java)](https://www.java.com)
[![Go](https://img.shields.io/badge/Go-🐹-cyan?logo=go)](https://go.dev)
[![Zig](https://img.shields.io/badge/Zig-⚡-orange?logo=zig)](https://ziglang.org)
[![Lines of Code](https://img.shields.io/badge/Lines-168-purple)]()
[![License](https://img.shields.io/badge/License-Solo%20King%20Public%20License-brightgreen)]()

> **"बड़े-बड़े डेवलपर AES और ChaCha पर झगड़ते हैं। सोलो किंग ने अपना खुद का सिफर बना लिया।"**

---

## 🔥 परिचय

**SKC-256 (सोलो किंग सिफर)** कोई मौजूदा एन्क्रिप्शन लाइब्रेरी नहीं है। यह एक **पूर्णतः नया, Feistel-आधारित, ARX (Addition-Rotation-XOR) एन्क्रिप्शन एल्गोरिदम** है जिसे **अकेले** डिज़ाइन किया गया है। इसकी सबसे बड़ी विशेषता यह है कि यह **एक ही फ़ाइल (`skc.poly`)** में **पाँच अलग-अलग प्रोग्रामिंग भाषाओं (Rust, Python, Java, Go, Zig)** में समान रूप से काम करता है।

इसे बनाने का उद्देश्य सिर्फ डेटा सुरक्षित करना नहीं, बल्कि दुनिया को यह दिखाना है कि **भाषाओं की सीमाएँ केवल कमज़ोर दिमागों के लिए होती हैं।**

---

## ✨ मुख्य विशेषताएँ (जो किसी और प्रोजेक्ट में नहीं हैं)

| विशेषता | विवरण |
| :--- | :--- |
| **🌐 पॉलीग्लॉट** | एक ही फ़ाइल को `.rs`, `.py`, `.java`, `.go`, या `.zig` की तरह रन करें। हर जगह एक जैसा आउटपुट। |
| **🔐 कस्टम एल्गोरिदम** | यह **AES या ChaCha20 नहीं है**। यह **SKC-256** है—एक 32-राउंड Feistel नेटवर्क जिसमें **TEA (Tiny Encryption Algorithm)** से प्रेरित ARX ऑपरेशन्स हैं। |
| **⚡ बिना किसी डिपेंडेंसी के** | मानक लाइब्रेरी के अलावा किसी बाहरी क्रेट / JAR / मॉड्यूल की आवश्यकता नहीं (सिर्फ SHA-256 के लिए मानक क्रिप्टो लाइब्रेरी)। |
| **📦 सिंगल-फाइल** | पूरा कोड 170 लाइन से भी कम में सिमटा हुआ है। कोई `src/` फोल्डर नहीं, कोई `node_modules` नहीं। |
| **🧠 एजुकेशनल वैल्यू** | यह प्रोजेक्ट सिखाता है कि कैसे एक कस्टम सिफर डिज़ाइन करें और उसे क्रॉस-लैंग्वेज कैसे बनाएँ। |

---

## 🚀 त्वरित शुरुआत

### पूर्व-आवश्यकताएँ
- कम से कम एक भाषा का कंपाइलर/इंटरप्रेटर इंस्टॉल हो (Rust, Python 3, Java 11+, Go 1.16+, Zig 0.11+)।
- टर्मिनल तक पहुंच।

### 1. रिपॉजिटरी क्लोन करें
```bash
git clone https://github.com/SoloKing/skc-256.git
cd skc-256