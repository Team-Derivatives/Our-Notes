# 🚀 Team Derivatives — Git & GitHub Workflow Guide (`scholarly`)

প্রজেক্টের কোড ম্যানেজমেন্ট, ব্রাঞ্চিং এবং টিম কোলাবরেশনের জন্য নিচের গাইডলাইনটি অনুসরণ করুন।

---

## পার্ট ১: Organization-এ Repository তৈরি ও `main` ব্রাঞ্চ লক করা (শুধু Owner করবেন)

### ১. নতুন Repository তৈরি করা

1. [https://github.com/Team-Derivatives](https://github.com/Team-Derivatives) লিংকে গিয়ে উপরের **`Repositories`** ট্যাবে ক্লিক করুন এবং সবুজ রঙের **`New`** বাটনে চাপুন। **Repository name** ঘরে লিখুন **`scholarly`** ( project name )।
2. **Visibility** সিলেক্ট করুন:
   - ফ্রি প্ল্যানে `main` ব্রাঞ্চ লক (**Branch Protection**) করতে চাইলে **`Public`** সিলেক্ট করুন (মনে রাখবেন `.env` ফাইল কখনোই আপলোড করবেন না)।
   - আর একান্তই গোপন রাখতে চাইলে **`Private`** দিন।
3. নিচে স্ক্রল করে **`Add a README file`** অপশনটি অন করুন এবং **Add .gitignore** ড্রপডাউন থেকে **`Node`** সিলেক্ট করুন (যাতে ভারী `node_modules` ফোল্ডার আপলোড না হয়)।
4. সবশেষে **`Create repository`** বাটনে ক্লিক করুন।
   - *Verification:* [https://github.com/Team-Derivatives/scholarly](https://github.com/Team-Derivatives/scholarly) পেজ ওপেন হবে এবং ভেতরে `README.md` ও `.gitignore` ফাইল দেখা যাবে।

### ২. `main` ব্রাঞ্চ লক করা (যাতে কেউ সরাসরি `main`-এ পুশ করতে না পারে)

1. রিপোজিটরির উপরের **`Settings`** ট্যাবে গিয়ে বাম পাশের মেনু থেকে **`Branches`** → **`Add branch protection rule`**-এ ক্লিক করুন। **Branch name pattern** ঘরে লিখুন **`main`**।
2. **`Require a pull request before merging`** চেকবক্সে টিক দিন এবং নিচে **Required approvals** ঘরে **`1`** সিলেক্ট করুন (যাতে ২ জন Owner-এর মধ্যে অন্তত ১ জন অ্যাপ্রুভ না করা পর্যন্ত কোড মার্জ না হয়)। নিচে স্ক্রল করে **`Create`** বাটনে ক্লিক করুন।
   - *Verification:* **Branch protection rules** তালিকায় `main` যুক্ত দেখা যাবে।

---

## পার্ট ২: ৬ জন মেম্বারের প্রথমবার Project Clone করা (শুধু ১ বার করতে হবে)

1. রিপোজিটরি লিংকে ([https://github.com/Team-Derivatives/scholarly](https://github.com/Team-Derivatives/scholarly)) গিয়ে সবুজ রঙের **`<> Code`** বাটনে ক্লিক করুন এবং **HTTPS লিংকটি** কপি করুন (`[https://github.com/Team-Derivatives/scholarly.git](https://github.com/Team-Derivatives/scholarly.git)`)। নিজের কম্পিউটারে **VS Code** ওপেন করুন (কোনো ফোল্ডার খোলা না থাকলে ভালো)।
2. কিবোর্ডে **`Ctrl + Shift + P`** (Mac হলে `Cmd + Shift + P`) চাপুন, **`git clone`** লিখে সিলেক্ট করুন, কপি করা লিংকটি পেস্ট করে **Enter** চাপুন।
3. ডাউনলোড সম্পন্ন হলে প্রথমে `cd scholarly` কমান্ডটি রান করুন। এরপর `code .` লিখে **Enter** চাপুন। তাহলে প্রজেক্টটি VS Code-এ ওপেন হবে।
   - *Verification:* VS Code-এর বাম পাশে ফাইলগুলো দেখা যাবে এবং একদম নিচের বাম কোণায় **`main`** লেখা দেখা যাবে।

---

## পার্ট ৩: প্রতিদিন কাজ করার সম্পূর্ণ সাইকেল (Branch, Code, Push, PR, Merge, Pull)

টিমের ৬ জন মেম্বার প্রতিদিন যেকোনো নতুন টাস্ক শুরু করলে নিচের ৬টি ধাপ ক্রমানুসারে অনুসরণ করবেন:

### ধাপ ১: কাজ শুরুর আগে `main` ব্রাঞ্চ আপডেট (Pull) করা

অন্য মেম্বাররা ইতিমধ্যে যে নতুন কোডগুলো `main`-এ যুক্ত করেছেন, তা নিজের পিসিতে আনার জন্য VS Code-এ টার্মিনাল (`Ctrl + ~`) খুলে লিখুন:

```bash
git checkout main
git pull origin main
```

- *Verification:* টার্মিনালে `Already up to date.` অথবা নতুন আসা ফাইলগুলোর নাম দেখা যাবে।

### ধাপ ২: নিজের টাস্কের জন্য নতুন Branch তৈরি করা

কখনোই `main` ব্রাঞ্চে কোড লিখবেন না। নিজের Jira টাস্কের আইডি (যেমন: `TASK-1`, `TASK-5`) অনুযায়ী নতুন ব্রাঞ্চ খুলুন:

```bash
git checkout -b TASK-5-setup-nextjs
```

- *Verification:* VS Code-এর নিচের বাম কোণায় `main` বদলে **`TASK-5-setup-nextjs`** লেখা দেখা যাবে।

### ধাপ ৩: কোড লেখা ও Save করা

এবার নিজের ফিচারের কোড লিখুন এবং সব ফাইল সেভ (`Ctrl + S`) করুন।

### ধাপ ৪: নিজেদের ব্রাঞ্চে Code Push করা

কাজ শেষ হলে টার্মিনালে নিচের ৩টি কমান্ড পরপর চালান (কমিট মেসেজের শুরুতে অবশ্যই `TASK-X` লিখবেন, তাহলে Jira কার্ডে অটোমেটিক আপডেট দেখাবে):

```bash
git add .
git commit -m "TASK-5: created basic layout and navbar"
git push -u origin TASK-5-setup-nextjs
```

- *(দ্রষ্টব্য: প্রথমবার পুশ করার সময় ব্রাউজারে GitHub লগইন পপ-আপ এলে **Sign in with your browser** দিয়ে অ্যাপ্রুভ করবেন।)*
- *Verification:* টার্মিনালে `[new branch] TASK-5-setup-nextjs -> TASK-5-setup-nextjs` লেখা আসবে।

### ধাপ ৫: Pull Request (PR) তৈরি করা (মেম্বার করবেন)

1. GitHub রিপোজিটরি পেজে ([https://github.com/Team-Derivatives/scholarly](https://github.com/Team-Derivatives/scholarly)) গেলে উপরে হলুদ/সবুজ বক্সে **`Compare & pull request`** বাটন দেখা যাবে—সেটিতে ক্লিক করুন।
2. নিশ্চিত হয়ে নিন উপরে **base: `main`** ← **compare: `TASK-5-setup-nextjs`** সিলেক্ট করা আছে। টাস্কের সংক্ষিপ্ত বিবরণ লিখে সবুজ রঙের **`Create pull request`** বাটনে ক্লিক করুন।
   - *Verification:* PR-টি তৈরি হয়ে **Pull requests** ট্যাবে ওপেন থাকবে।

### ধাপ ৬: Code Review ও Merge করা (Owner করবেন)

1. ফাহিম বা তৌহিদ ভাই (২ জন Owner-এর যেকোনো একজন) GitHub-এর **Pull requests** ট্যাবে গিয়ে মেম্বারের PR-টি ওপেন করবেন। **Files changed** ট্যাবে কোড ঠিক আছে কি না দেখে **`Review changes`** → **`Approve`** → **`Submit review`** দেবেন।
2. এরপর সবুজ রঙের **`Merge pull request`** → **`Confirm merge`** বাটনে ক্লিক করবেন।
   - *Verification:* PR-টির স্ট্যাটাস বেগুনি রঙের **Merged** দেখাবে এবং কোডটি মূল `main` ব্রাঞ্চে যুক্ত হয়ে যাবে।

---

## পার্ট ৪: জরুরি নিয়ম ও কমান্ড চিটশিট (গ্রুপে পিন করে রাখার জন্য)

| কাজ | কমান্ড | কখন চালাবেন? |
| --- | --- | --- |
| লেটেস্ট কোড নেওয়া | `git pull origin main` | প্রতিদিন কাজ শুরু করার আগে (`main` ব্রাঞ্চে থাকা অবস্থায়) |
| নতুন ব্রাঞ্চ খোলা | `git checkout -b TASK-X-task-name` | নতুন কোনো টাস্ক শুরু করার সময় |
| কোন ব্রাঞ্চে আছেন দেখা | `git branch` | ভুল ব্রাঞ্চে কোড লিখছেন কি না তা চেক করতে |
| কোড পুশ করা | `git add .` → `git commit -m "TASK-X: msg"` → `git push -u origin branch-name` | টাস্কের কাজ শেষ হওয়ার পর |

### ৩টি গোল্ডেন রুল (সবাই মানবেন)

1. **কখনোই `git push origin main` দেবেন না।**
2. **কখনোই `.env` ফাইল GitHub-এ পুশ করবেন না** (`.gitignore` ফাইলে `.env` লেখা আছে কি না নিশ্চিত হয়ে নেবেন)।
3. **একই সময়ে ২ জন একই ফাইলে কাজ করবেন না**, তাহলে Merge Conflict হবে না।
