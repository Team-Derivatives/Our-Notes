সফটওয়্যার ইন্ডাস্ট্রিতে কোড হিস্ট্রি পরিষ্কার ও প্রফেশনাল রাখার জন্য **Conventional Commits** এবং **Atomic Commit** নিয়মের সাথে **Jira Task ID** যুক্ত করে কমিট করা হয়। টিমের সবার জন্য **ফরম্যাট A** অনুসরণ করে নিচে সম্পূর্ণ গাইডলাইনটি দেওয়া হলো:

---

### ১. Commit Message-এর স্ট্যান্ডার্ড কাঠামো (Format A)

কমিট মেসেজের শুরুতে Jira ID রেখে নিচের কাঠামোটি অনুসরণ করবেন:

```text
<JIRA-ID>: <type>(<scope>): <short summary>

[optional body - কেন এবং কী পরিবর্তন করা হয়েছে তার বিস্তারিত]

```

* **`<JIRA-ID>`:** আপনার Jira কার্ডের আইডি (যেমন: `TASK-12`, `TASK-15`)।
* **`<type>`:** কাজের ধরন (যেমন: `feat`, `fix`, `refactor`, `chore`)।
* **`(<scope>)`:** প্রজেক্টের কোন মডিউল বা অংশে কাজ হয়েছে তা বোঝাতে এটি ব্যবহৃত হয়—যেমন: `auth`, `navbar`, `api`, `ui` (এটি অপশনাল, তবে ব্যবহার করা ভালো অভ্যাস)।
* **`<short summary>`:** কী পরিবর্তন করা হয়েছে তার সংক্ষিপ্ত বর্ণনা।

**উদাহরণ:**

```bash
git commit -m "TASK-12: feat(auth): add google oauth login"

```

---

### ২. সবচেয়ে ব্যবহৃত Commit Types

| Type | কখন ব্যবহার করবেন? | সঠিক উদাহরণ (Format A) |
| --- | --- | --- |
| **`feat`** | নতুন কোনো ফিচার বা UI কম্পোনেন্ট যোগ করলে | `TASK-12: feat(auth): add google oauth login` |
| **`fix`** | কোনো বাগ (Bug) বা এরর ফিক্স করলে | `TASK-15: fix(navbar): resolve mobile menu overflow` |
| **`refactor`** | ফিচার বা বাগ ফিক্স নয়, শুধু কোডের গঠন/মান উন্নত করলে | `TASK-18: refactor(api): simplify user data fetching logic` |
| **`style`** | কোডের লজিক ঠিক রেখে ফরম্যাটিং, সেমিকোলন বা স্পেসিং ঠিক করলে | `TASK-20: style(ui): format code with prettier` |
| **`docs`** | শুধু ডকুমেন্টেশন বা `README.md` আপডেট করলে | `TASK-21: docs: update local setup instructions` |
| **`perf`** | কোডের পারফরম্যান্স বা স্পিড বাড়ালে | `TASK-22: perf(db): add index to user email column` |
| **`test`** | ইউনিট টেস্ট বা ইন্টিগ্রেশন টেস্ট যোগ/আপডেট করলে | `TASK-24: test(auth): add unit tests for login service` |
| **`chore`** | প্যাকেজ ইনস্টল, `.gitignore` বা বিল্ড কনফিগারেশন বদলালে | `TASK-25: chore(deps): install axios and update package.json` |

---

### ৩. ইন্ডাস্ট্রির ৫টি গোল্ডেন রুল

1. **Atomic Commits (এক কমিটে একটাই কাজ):**
একই কমিটে লগইন পেজ ডিজাইন, বাগ ফিক্স এবং প্যাকেজ ইনস্টল—সব একসাথে করবেন না। প্রতিটি আলাদা কাজের জন্য আলাদা কমিট করুন। এতে ভবিষ্যতে কোনো সমস্যা হলে নির্দিষ্ট কমিটটি সহজেই রিভার্ট (`git revert`) করা যায়।
2. **Imperative Mood ব্যবহার করুন (আদেশসূচক ক্রিয়া):**
কমিট মেসেজ সবসময় বর্তমান কালের আদেশসূচক শব্দ দিয়ে শুরু করবেন। যেমন: `Added` বা `Adding` না লিখে লিখুন **`add`**, `Fixed` না লিখে লিখুন **`fix`**।
* *মনে রাখার সূত্র:* বাক্যটি এভাবে মিলিয়ে দেখুন—"If applied, this commit will **[your summary]**" → "...**add user profile card**"।


3. **৫০ অক্ষরের নিয়ম ও পংচুয়েশন:**
সাবজেক্ট লাইনটি **৫০ অক্ষরের (characters)** মধ্যে সংক্ষিপ্ত রাখুন, বর্ণনার প্রথম অক্ষর ছোট হাতের রাখুন এবং বাক্যের শেষে ফুলস্টপ (`.`) দেবেন না।
4. **অন্ধভাবে `git add .` দেবেন না:**
কমিট করার আগে সবসময় চেক করুন কোন ফাইলগুলো স্টেজ হচ্ছে। অপ্রয়োজনীয় `console.log`, টেস্ট ফাইল বা সিক্রেট ফাইল (`.env`) যেন না যায়, সেজন্য নির্দিষ্ট ফাইল ধরে অ্যাড করুন।
5. **ব্রাঞ্চ ও কমিটে একই Jira ID রাখা:**
ব্রাঞ্চের নাম এবং কমিট মেসেজে একই Jira ID থাকলে কোড রিভিউ এবং প্রজেক্ট ট্র্যাকিং অনেক সহজ হয়।

---

### ৪. ভালো বনাম খারাপ Commit Message

* **খারাপ:** `git commit -m "fixed bug"` *(কোন টাস্ক, কী বাগ এবং কোথায় ফিক্স হয়েছে বোঝা যাচ্ছে না)*
* **ভালো:** `git commit -m "TASK-19: fix(cart): prevent negative item quantity"`
* **খারাপ:** `git commit -m "TASK-10: updated files and added navbar and footer"` *(অনেক কাজ একসাথে এবং পাস্ট টেন্স)*
* **ভালো (আলাদা দুটি Atomic Commit):**
```bash
git commit -m "TASK-10: feat(ui): create responsive navbar component"
git commit -m "TASK-10: feat(ui): add footer with social links"

```



---

### ৫. বাস্তব প্রজেক্টের সম্পূর্ণ Workflow (Branch থেকে Push পর্যন্ত)

ধরুন, Jira-তে আপনার টাস্কের আইডি **`TASK-14`** এবং কাজটি হলো লগইন ফর্ম তৈরি করা। টার্মিনালে নিচের ক্রম অনুযায়ী কাজ করবেন:

1. **Jira ID অনুযায়ী নতুন ব্রাঞ্চ খুলুন:**
```bash
git checkout -b TASK-14-login-form

```


2. **কোড লেখার পর কোন কোন ফাইল পরিবর্তন হয়েছে তা দেখুন:**
```bash
git status

```


3. **ফাইলের ভেতরে ঠিক কী কোড পরিবর্তন হয়েছে তা রিভিউ করুন:**
```bash
git diff

```


4. **নির্দিষ্ট ফাইল স্টেজিং এরিয়ায় নিন:**
```bash
git add src/components/LoginForm.jsx

```


5. **Format A অনুযায়ী কমিট করুন:**
```bash
git commit -m "TASK-14: feat(auth): create login form UI with validation"

```


*(যদি বিস্তারিত ব্যাখ্যা লেখার প্রয়োজন হয়, তবে দুই লাইন গ্যাপ দিয়ে বডি লিখতে পারেন:)*
```bash
git commit -m "TASK-14: fix(auth): handle expired refresh token" -m "Redirect user to login page when refresh token returns 401 status."

```


6. **রিমোট ব্রাঞ্চে কোড পুশ করুন:**
```bash
git push -u origin TASK-14-login-form

```



---

### ৬. ইন্ডাস্ট্রি প্রো-টিপ: Jira Smart Commits

আপনাদের GitHub রিপোজিটরি যদি Jira-এর সাথে ইন্টিগ্রেট করা থাকে, তবে কমিট মেসেজের শেষে বিশেষ কিছু হ্যাশট্যাগ লিখে পুশ করার সাথে সাথেই Jira বোর্ডের কার্ড অটোমেটিক আপডেট করা যায়:

* **Jira কার্ডে কমেন্ট যোগ করতে (`#comment`):**
```bash
git commit -m "TASK-14: feat(auth): add password toggle #comment Added show/hide password eye icon"

```


* **কাজের সময় লগ করতে (`#time`):**
```bash
git commit -m "TASK-14: fix(auth): fix email regex bug #time 1h 30m"

```


* **কাজ শেষ হলে কার্ডের স্ট্যাটাস বদলাতে (`#in-review` বা `#done`):**
```bash
git commit -m "TASK-14: feat(auth): complete login integration #in-review"

```



---

### ৭. কমিট করার আগের দ্রুত চেকলিস্ট

* মেসেজের শুরুতে সঠিক **Jira ID** (যেমন: `TASK-14:`) আছে কি না?
* কাজের ধরন অনুযায়ী সঠিক **Type** (`feat`, `fix`, `refactor`, `chore`) দেওয়া হয়েছে কি না?
* মেসেজটি সংক্ষিপ্ত এবং **Present/Imperative** টেন্সে লেখা হয়েছে কি না (`add`, `fix`, `update`)?
* `git status` দিয়ে নিশ্চিত হয়েছেন কি না যে কোনো অপ্রয়োজনীয় বা গোপন ফাইল যাচ্ছে না?
