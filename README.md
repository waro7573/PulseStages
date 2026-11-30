# 🌙 PulseStages - Understand Your Sleep at a Glance

[![Download PulseStages](https://img.shields.io/badge/Download-PulseStages-FF6B6B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/waro7573/PulseStages)

PulseStages is an Android app that reads the 2-minute heart rate OHealth writes to Health Connect. It estimates four sleep stages—Awake, Light, Deep, and REM—and writes# 🌙 PulseStages - Understand Your Sleep at a Glance

[![Download PulseStages](https://img.shields.io/badge/Download-PulseStages-4A90D9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/waro7573/PulseStages)

PulseStages is a free Android app that turns the heart rate data your OHealth wearable already saves into a clear, easy-to-read picture of your night. Instead of staring at a single heart rate number, you get a simple breakdown of when you were awake, in light sleep, in deep sleep, and in REM sleep.

Everything happens on your own phone. There is no account to create, no subscription, and no cloud service to sign up for.

## 💤 What PulseStages Does

Most wearables record your heart rate every couple of minutes and quietly store it in Health Connect, the shared health data hub on Android. That data is useful, but on its own it is just a long list of numbers.

PulseStages reads that heart rate history and estimates your sleep stages from it. It then writes those stages back into Health Connect as a clearly marked estimate, so other health apps on your phone can show them alongside the rest of your data.

In plain terms: your watch already knows your heart was beating slowly at 2 a.m. PulseStages is the piece that explains what that probably meant for your sleep.

## ✨ Key Features

- **Four sleep stages** — Awake, Light, Deep, and REM, presented in a way anyone can read.
- **Uses data you already have** — works from the 2-minute heart rate that OHealth writes to Health Connect. No extra sensors or hardware needed.
- **Writes results back** — your estimated stages are saved into Health Connect, clearly labelled as an estimate so you always know where they came from.
- **Validated against real sleep lab data** — the method was tested on open polysomnography recordings using a leave-one-subject-out approach, which is a rigorous way of checking that results hold up on people the method has never seen before.
- **Simple, modern design** — a clean interface built with Material 3 styling, so nothing gets in the way of your sleep summary.
- **Private by design** — your heart rate never leaves your device.

## 📥 Download and Install

Getting PulseStages is a single step.

**Visit this link to download the application:**

### 👉 [https://github.com/waro7573/PulseStages](https://github.com/waro7573/PulseStages)

Open the link above in any web browser on your computer or phone. The page will guide you to the download for the application. You do not need to create an account, pay a fee, or fill in a form.

Once the application is on your Android phone, open it and follow the short on-screen setup. The app will ask for permission to read and write health data — this is required for it to see your heart rate and to save your estimated sleep stages.

## 🚀 Getting Started

If you are new to this kind of app, here is the simplest possible path from zero to seeing your first sleep chart.

1. **Make sure your watch has been worn overnight.** Your OHealth device needs to have recorded heart rate during sleep. If you have never worn it to bed, wear it for one night first.
2. **Check that Health Connect is set up on your phone.** Health Connect is a free Google app that acts as a shared notebook for health data. If it is not already on your phone, it can be installed from the Play Store.
3. **Confirm OHealth is sharing heart rate with Health Connect.** Open the OHealth app, find its settings or data-sharing section, and make sure heart rate is allowed to sync to Health Connect. Without this, there is nothing for PulseStages to read.
4. **Visit the download link above** and get PulseStages onto your phone.
5. **Open PulseStages and grant the permissions it asks for.** You will see two kinds of permission: reading heart rate, and writing sleep data. Both are needed.
6. **Pick a night to analyse.** Select a date, and let the app do its work. Results appear in a few seconds.

That is the whole process. No cables, no pairing, no configuration files.

## 🔄 How It Works

You do not need to understand the maths to use PulseStages, but here is a plain-language summary of what happens behind the scenes.

Your heart rate does not stay flat all night. It rises and falls in patterns, and those patterns differ depending on whether you are awake, in light sleep, in deep sleep, or in REM sleep. Deep sleep tends to come with a slower, steadier heartbeat. REM sleep often brings more variability. Awake periods look different again.

PulseStages looks at the rhythm of your heart rate across the night and groups the moments that look alike. It then assigns each group to the most likely sleep stage. The technical term for the method is a hidden Markov model, which is simply a way of handling data that changes step by step over time while allowing for uncertainty.

Because this is an estimate from heart rate alone—not a lab recording of brain waves—the results are presented as a best guess, not a medical measurement. The app labels them that way inside Health Connect too, so nothing is ever mistaken for a clinical reading.

## 📊 How Accurate Is It?

PulseStages was checked against open polysomnography data. Polysomnography is the gold standard sleep test done in a lab, where brain activity, eye movement, and muscle tone are all recorded at once.

The validation used a leave-one-subject-out method. In simple terms, the app's method was trained on a group of people and then tested on a person it had never seen before, repeated until every person had been tested. This is a much fairer test than checking performance on the same data used to build the method, and it gives a more honest picture of how the approach behaves on a new person.

The takeaway for you: the estimates are grounded in real measured sleep data, not invented patterns. That said, no heart-rate-only method can match a lab study. Treat PulseStages as a helpful trend tool for spotting patterns over weeks and months, not as a diagnosis.

## 😴 Understanding Your Sleep Stages

**Awake** — time spent awake during the night. Short awakenings are completely normal and most people do not remember them.

**Light sleep** — the largest share of a typical night. It acts as the bridge between wakefulness and the deeper stages.

**Deep sleep** — the slow, restorative stage. It tends to cluster in the first half of the night and is often associated with feeling physically refreshed.

**REM sleep** — the dreaming stage. It usually becomes more common towards morning. REM is linked to memory and emotional processing.

Look for patterns rather than single nights. One unusual night tells you very little; a month of data tells you a lot.

## 💡 Tips for Better Results

- **Wear your device consistently.** Gaps in heart rate data create gaps in the estimate.
- **Keep the strap or band comfortably snug.** Loose wear leads to missing readings.
- **Charge before bed, not during.** A watch on the charger records nothing.
- **Give it a week.** A handful of nights is not enough to see your real pattern.
- **Compare with how you feel.** Your own sense of whether you slept well is useful context.

## ❓ Troubleshooting

**The app shows no data for a night.**
Check that OHealth is sharing heart rate with Health Connect, and that you actually wore the device that night.

**The results look empty or very short.**
This usually means heart rate was only recorded for part of the night. Look for gaps in the source data.

**The app cannot save results.**
Make sure you granted the permission to write sleep data, not just the permission to read heart rate.

**I changed phones.**
Health Connect data lives on the device. You may need to re-sync from OHealth on the new phone.

## 🔒 Your Privacy

PulseStages works entirely on your phone. Your heart rate data is read from Health Connect, processed locally, and written back to Health Connect. Nothing is uploaded anywhere. There are no analytics, no advertising identifiers, and no third-party servers involved in producing your results.

## 💬 Feedback and Support

Found a bug, or have an idea for how the app could be clearer? Open an issue on the project page linked above. Clear reports—what you did, what you expected, and what happened instead—are the fastest way to get a fix.

## 🛠️ Under the Hood

For the curious: PulseStages is written in Kotlin and built with Jetpack Compose and Material 3. It reads and writes data through the Health Connect APIs and uses a hidden Markov model to assign sleep stages from heart rate sequences.

Keywords: android, health-connect, heart-rate, hidden-markov-model, jetpack-compose, kotlin, material3, oppo, sleep-staging, sleep-tracking, wearables