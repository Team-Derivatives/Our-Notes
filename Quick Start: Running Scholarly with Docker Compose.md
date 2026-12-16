## 🚀 Quick Start: Running Scholarly with Docker Compose

---

### ধাপ ১: WSL 2 ইনস্টল করা

Windows-এ Docker মসৃণভাবে চালানোর জন্য প্রথমে WSL 2 চালু করতে হবে:

1. Windows Start মেনুতে **PowerShell** সার্চ করে মাউসের ডান বাটনে ক্লিক করে **Run as administrator** হিসেবে ওপেন করুন।
2. নিচের কমান্ডটি রান করুন:
```powershell
wsl --install

```


3. ইনস্টল শেষ হলে **পিসি Restart দিন**।
4. পিসি চালু হওয়ার পর আবার PowerShell ওপেন করে WSL 2 ডিফল্ট ভার্সন হিসেবে সেট করুন:
```powershell
wsl --set-default-version 2

```



*যাচাই করুন:* টার্মিনালে `wsl -l -v` লিখলে ভার্সনের ঘরে **`2`** দেখাবে।

---

### ধাপ ২: Docker Desktop ইনস্টল করা

1. অফিশিয়াল ওয়েবসাইট (`[docker.com/products/docker-desktop](https://docker.com/products/docker-desktop)`) থেকে Windows-এর জন্য **Docker Desktop** ডাউনলোড করে ইনস্টলার রান করুন।
2. ইনস্টলেশনের সময় **Use WSL 2 instead of Hyper-V** অপশনটিতে টিক চিহ্ন দেওয়া আছে কি না নিশ্চিত হয়ে **Ok** চাপুন।
3. ইনস্টল শেষে পিসি আবার Restart চাইলে দিন এবং Start মেনু থেকে **Docker Desktop** অ্যাপটি ওপেন করুন।

*যাচাই করুন:* Docker Desktop উইন্ডোর একদম নিচে বাম কোণায় সবুজ রঙে **Engine running** লেখা দেখাবে। (প্রতিবার পিসি অন করার পর প্রজেক্ট চালানোর আগে Docker Desktop অ্যাপটি চালু রাখতে হবে)।

---

### ধাপ ৩: প্রজেক্ট সেটআপ ও `.env` ফাইল তৈরি

1. গিটহাব থেকে প্রজেক্ট ক্লোন করুন (অথবা আগের ফোল্ডারে `git pull` দিন):
```bash
git clone <your-repo-link>
cd Scholarly

```


2. `backend` ফোল্ডারের ভেতরে `.env` নামে একটি ফাইল তৈরি করে সেখানে টিমের শেয়ার করা **NeonDB** কানেকশন URL এবং অন্যান্য ভেরিয়েবল বসান:
```env
DATABASE_URL="your-neondb-connection-string"
PORT=5000

```



*যাচাই করুন:* `Scholarly/backend/.env` ফাইলটি তৈরি হয়েছে এবং রুট ফোল্ডারে `docker-compose.yml` ফাইলটি দেখা যাচ্ছে।

---

### ধাপ ৪: প্রজেক্ট রান ও বন্ধ করার কমান্ড (Build, Up, Down)

VS Code টার্মিনাল বা Git Bash-এ প্রজেক্টের মূল ফোল্ডারে (`Scholarly/`) গিয়ে নিচের কমান্ডগুলো ব্যবহার করবেন:

1. **প্রথমবার বিল্ড ও চালু করতে (অথবা কেউ নতুন `npm` প্যাকেজ ইনস্টল করলে):**
```bash
docker compose up --build

```


2. **প্রতিদিন সাধারণভাবে প্রজেক্ট চালু করতে:**
```bash
docker compose up

```


*(টার্মিনাল ফ্রি রাখতে চাইলে `docker compose up -d` ব্যবহার করতে পারেন)*।
3. **কাজ শেষে কন্টেইনার বন্ধ করতে:**
টার্মিনালে `Ctrl + C` চাপুন এবং পুরোপুরি বন্ধ করতে নিচের কমান্ডটি দিন:
```bash
docker compose down

```



*যাচাই করুন:* কন্টেইনার চালু অবস্থায় ব্রাউজারে `http://localhost:3000` ওপেন করলে Frontend এবং `http://localhost:5000`-এ Backend চলতে দেখা যাবে।

---

### টিম মেম্বারদের জন্য ২টি জরুরি নিয়ম

* **নতুন প্যাকেজ যোগ হলে:** টিমের কেউ `package.json`-এ নতুন প্যাকেজ যোগ করলে `git pull` দেওয়ার পর অবশ্যই একবার `docker compose up --build` চালাতে হবে।
* **Prisma স্কিমা বদলালে:** কেউ ডাটাবেস টেবিল পরিবর্তন করলে `docker compose exec backend npx prisma generate --config prisma7.config.ts` রান করে নিতে হবে।
