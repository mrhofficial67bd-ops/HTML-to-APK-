# APK Builder Studio — Railway Deployment

এই ZIP-এ Telegram bot-এর আপডেট করা সোর্স কোড আছে। এটি আগের CreatorX APK Build API-ই ব্যবহার করে; তাই বর্তমান build flow (app name + HTML/HTM/ZIP + PNG/JPEG icon) অক্ষুণ্ণ রাখা হয়েছে।

## কী নতুন হয়েছে
- নতুন Main Menu: Create APK, How it works, About Developer, Support, Join Channel
- প্রতিটি তথ্য পাতায় Back to menu
- About Developer-এর নাম, পরিচিতি ও সোশ্যাল লিংক Railway Variables থেকে কনফিগার করা যায়
- Support ও Channel URL কনফিগার করা যায়
- Build চলাকালে একই চ্যাট থেকে একাধিকবার Build চাপলে duplicate build শুরু হবে না
- How it works-এ বর্তমান API-র সীমাবদ্ধতা পরিষ্কারভাবে জানানো হয়

## GitHub-এ আপলোড
1. ZIP extract করো।
2. Extract করা ফোল্ডারের ভেতরের ফাইলগুলো (main.py, requirements.txt, Procfile, railway.toml, apk_converter_banner.png, README_BN.md, .env.example) তোমার আগের GitHub repository-র root-এ upload করো।
3. GitHub-এ পুরোনো ফাইল overwrite/replace করো। একই নামে nested folder তৈরি কোরো না।
4. Commit changes করো।
5. Railway-তে আগের Project-টি একই GitHub repository-র সঙ্গে connected থাকলে নতুন commit detect করে deploy করবে। Deploy Logs-এ সফলভাবে চালু হয়েছে কি না দেখো।

## Railway Variables
আগের `BOT_TOKEN` Variable অক্ষত রাখবে। নতুন করে token বানানোর দরকার নেই। নিচের optional variables যোগ করো:

- `DEVELOPER_NAME` = About-এ দেখানোর নাম
- `DEVELOPER_BIO` = সংক্ষিপ্ত পরিচিতি
- `DEVELOPER_WEBSITE` = সম্পূর্ণ URL, যেমন https://example.com
- `DEVELOPER_FACEBOOK` = Facebook profile/page URL
- `DEVELOPER_YOUTUBE` = YouTube channel URL
- `DEVELOPER_GITHUB` = GitHub profile URL
- `DEVELOPER_TELEGRAM` = Telegram profile/channel URL
- `SUPPORT_URL` = Support chat/group/bot URL
- `CHANNEL_URL` = Telegram channel URL

সব URL `https://` বা `http://` দিয়ে শুরু হওয়া পূর্ণ URL দেবে। যেসব লিংক দেবে না, সেগুলোর বাটন About-এ দেখাবে না; Support/Channel সেট না থাকলে সেটআপ নির্দেশনা দেখাবে।

## গুরুত্বপূর্ণ API সীমাবদ্ধতা
বর্তমান `https://app-creator-x.ueu.workers.dev/api/v1/build` API-তে কোড থেকে শুধু `app_name`, `html` ফাইল এবং `icon` ফাইল পাঠানো হয়। তাই Package Name, Version, Permissions, Splash Screen, Theme ইত্যাদি এখানে বাস্তবে পরিবর্তন করা যাবে না। এগুলো কাজ করাতে হলে CreatorX API-তে ওই field-গুলোর documented support লাগবে অথবা অন্য Build API/নিজস্ব Android build backend তৈরি করতে হবে। এই ZIP-এ ভুয়া/কাজ না-করা customization button যোগ করা হয়নি।

## নিরাপত্তা
- `BOT_TOKEN` GitHub-এ কখনো upload করবে না। এটি শুধু Railway Variables-এ রাখবে।
- `.env.example`-এ কোনো আসল token নেই; এটি কেবল variable-গুলোর তালিকা।
- Railway-র আগের Project বা Variables delete কোরো না।

## Build-এর বাস্তব সীমা
- HTML/HTM/ZIP: সর্বোচ্চ 10 MiB
- PNG/JPEG icon: সর্বোচ্চ 6 MiB এবং 4 megapixels
- CreatorX response-এ APK এলে বট সেটি পাঠায়। Build service-এর availability/সীমাবদ্ধতা এই bot code-এর নিয়ন্ত্রণে নেই।
- বর্তমান APK temporary signing key দিয়ে test build তৈরি করে; আগের APK-র update হিসেবে ব্যবহার করা যায় না।
