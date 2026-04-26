# ⚡ QUICK START GUIDE

## Run B.Pharm Platform in 2 Minutes! 🚀

---

### **FASTEST WAY: Using Docker**

```bash
# 1. Clone
git clone https://github.com/Akshay0225/Akshay0225.git
cd Akshay0225/bpharm-platform

# 2. Setup
cp .env.example .env

# 3. Run
docker-compose up --build

# Done! ✅
```

**Access:**
- 🌐 Web: http://localhost:3000
- 📚 API: http://localhost:5000/api
- ✅ Health: http://localhost:5000/api/health

---

### **Local Setup (Without Docker)**

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend (new terminal)
cd frontend
npm install
npm start
```

---

### **Test It Works**

```bash
# Check API
curl http://localhost:5000/api/health

# Should return: ✅ Server is running
```

---

## 📝 First Steps

1. Open http://localhost:3000
2. Click "Register"
3. Fill in student details
4. Login
5. Explore subjects!

---

## 🎓 Demo Student

```
Email: student@bpharm.com
Password: student@12345
```

---

**That's it! You're ready to go!** 🎉

For detailed instructions, see `INSTALLATION.md`
