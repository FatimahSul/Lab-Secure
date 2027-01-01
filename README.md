![Lab Secure: voice-based access control for laboratories](docs/banner.png)

# Lab Secure

**A mobile app that confirms who is entering a laboratory by listening to them.** It integrates voice identification with automatic speech recognition (ASR) to authenticate users' identities. The user reads a random sentence aloud. ASR checks that they said the right words, then a deep learning model checks that the voice belongs to the account owner.

Graduation project, B.Sc. in Computer Science, Qassim University, 2024.
Original title: *Voice-Based User Identification and ASR Technology for Authentication Checkpoints.*

> This repository documents the project: its idea, design, implementation and results. It does not include the full source code.

**Contents:** [The problem](#the-problem) · [What makes it different](#what-makes-it-different) · [Features](#features) · [How it works](#how-it-works) · [Architecture](#architecture) · [Speech recognition](#step-1-speech-recognition) · [Voice identification](#step-2-voice-identification) · [Database](#database) · [Results](#results) · [Limitations](#limitations) · [Team](#team)

## The problem

Laboratories need to know who is coming in. Passwords can be guessed or shared, and cards can be lost or handed to someone else. Both prove that a person *knows* or *has* something, not *who they are*.

A voice is tied to the person and needs no extra equipment beyond a phone's microphone. But voice alone has a weakness: it can be recorded and played back. Lab Secure was designed around that weakness.

## What makes it different

| Approach | What it checks | Weak point |
|---|---|---|
| Password | Something you know | Can be guessed or shared |
| Access card | Something you have | Can be lost or lent |
| Voice with a fixed phrase | Who you are | A recording of the phrase can be replayed |
| **Lab Secure** | **Your account, the words you say now, and your voice** | See [Limitations](#limitations) |

- **Two checks in one action.** Reading one sentence tests both the words and the voice.
- **A random sentence every time.** An old recording is unlikely to contain the right words, which makes replay harder.
- **No special hardware.** It runs on an ordinary Android phone.
- **A person stays in control.** Nobody can use the system until a manager approves their registration.
- **Enrollment is short.** Four recordings are enough, because the model is already trained to tell voices apart.

## Features

### Getting started

![Welcome, voice enrollment and user home screens](docs/enrollment.png)

- Sign up as a student, staff member or teacher, or as a manager
- Log in with email and password, and reset a forgotten password by email
- Record four voice samples at first login, with playback and delete. The app does not continue until this is done

### Authentication

![Reading the sentence and access confirmed screens](docs/authentication.png)

- Hear the sentence first through text-to-speech
- Ask for another sentence if the current one is unclear
- See the recognized words live while speaking
- Get a clear green or red result. **Submit** stays disabled until the words match

### For managers

![Manager home, registration requests and reports screens](docs/manager.png)

- Accept or delete registration requests
- Add, edit and delete the sentences used for authentication
- View daily and monthly reports of who entered the laboratory and when

*The screenshots use test data.*

## How it works

```mermaid
flowchart TD
    A[User logs in with email and password] --> B[App shows a random sentence]
    B --> C[User reads it aloud]
    C --> D{Do the words match?}
    D -- No --> B
    D -- Yes --> E[Recording is sent to the Flask API]
    E --> F[Deep Speaker finds the closest enrolled voice]
    F --> G{Is it the logged-in user?}
    G -- Yes --> H[Access confirmed]
    G -- No --> I[Authentication fails]
```

The cheaper check runs first. The server is only asked to identify the voice once the words are correct.

## Architecture

The system follows a client-server design: a Flutter app, Firebase for accounts and data, and a separate Python server for the voice model.

```mermaid
flowchart TD
    APP["Flutter app<br/>user and manager screens, speech recognition"]
    FA["Firebase Authentication<br/>accounts"]
    FS[("Firestore<br/>profiles and sentences")]
    ST[("Firebase Storage<br/>voice samples")]
    API["Flask API in Docker on Google Cloud<br/>Deep Speaker model"]
    APP -- log in --> FA
    APP -- read and write --> FS
    APP -- enroll --> ST
    APP <-- recording / predicted user --> API
    ST -- enrolled samples --> API
```

| Part | Technology | Why |
|---|---|---|
| Mobile app | Flutter, Dart, Android Studio | One codebase that can target Android and iOS |
| Accounts | Firebase Authentication | Ready-made email and password login |
| Data | Cloud Firestore | Flexible documents and real-time updates |
| Audio files | Firebase Storage | Built for user files such as audio |
| Speech recognition | `speech_to_text` | Free, easy to integrate with Flutter |
| Voice identification | Python, Deep Speaker | Open source, customizable, works with short speech |
| API | Flask | Connects the app to the Python model |
| Deployment | Docker, Google Cloud | Scalable hosting for the model |

Separating the model from the app keeps the heavy computation off the phone.

## Step 1: Speech recognition

This step answers: **did the user say the right sentence?**

1. The app picks a random sentence from Firestore.
2. `speech_to_text` uses the phone's own speech recognition engine to turn speech into text, live.
3. The result is compared with the sentence on screen, ignoring letter case and punctuation.
4. If they match, **Submit** becomes active. If not, the user tries again.

We compared this package with `alan_voice`, Picovoice and Cheetah/Leopard. We chose it because it is free, simple and integrates directly with Flutter.

## Step 2: Voice identification

This step answers: **whose voice is it?**

We used **Deep Speaker** (Li et al., 2017), a neural network that turns a recording into an *embedding*: a list of numbers that represents the voice. Recordings of the same person produce embeddings that are close together.

The project uses the **ResCNN** version with **pre-trained weights** learned with triplet loss. Triplet loss trains on three clips at a time: two from one speaker and one from another. It pulls the matching pair together and pushes the other away.

What the server does with each request:

1. Check that an audio file was received
2. Convert it from AAC to WAV using FFmpeg
3. Extract MFCC features, which describe the sound of the voice over time
4. Produce the embedding with Deep Speaker
5. Measure its cosine similarity to every enrolled voice
6. Return the user ID of the closest one

The app then compares that ID with the logged-in user. The core of the server code:

```python
mfcc = sample_from_mfcc(read_mfcc(f, SAMPLE_RATE), NUM_FRAMES)
prediction = model.m.predict(np.expand_dims(mfcc, axis=0))
# ... cosine similarity against each enrolled voice ...
predicted_speaker_index = np.argmax(similarities)
predicted_speaker = UIDlist[predicted_speaker_index]
```

### Why Deep Speaker?

We reviewed five options before choosing:

| Option | Main reason for or against |
|---|---|
| **Deep Speaker** (chosen) | Free, open source, customizable, suits short recordings |
| Azure Speaker Recognition | Accurate, but paid and dependent on a cloud provider |
| x-vector | Strong on long recordings, weaker on short ones |
| VoiceMap | Needs little data, but not suited to high-security use |
| SIIP | Built for law enforcement to identify unknown speakers |

## Database

Firestore has three main collections. Audio files live in Firebase Storage, and Firestore keeps their links.

| Collection | What it stores |
|---|---|
| `users` | Name, email, ID number, role, approval status, and whether the account is a manager |
| `random_text` | The sentences that managers prepare |
| `recordings` | Links to each user's voice samples |

The user's unique ID connects the account, the profile and the recordings. Saving the links looks like this:

```dart
await FirebaseFirestore.instance.collection("recordings").doc(
    FirebaseAuth.instance.currentUser!.uid).set({
  'recordings': _recordings,
}, SetOptions(merge: true));
```

<details>
<summary><b>Class diagram</b></summary>

![Class diagram](docs/class-diagram.png)
</details>

<details>
<summary><b>Use case diagram</b></summary>

![Use case diagram](docs/use-cases.png)
</details>

## Results

**The voice model identified the speaker correctly in 93% of tests.**

| Test setup | |
|---|---|
| Speakers | About 80, with varied languages and accents |
| Samples | 4 per speaker, 2 to 5 seconds each, WAV at 16 kHz |
| Sources | Two public datasets (CMU ARCTIC and Speaker Recognition Audio Dataset) and our own recordings |
| Environment | Google Colab |

How the 78 speakers in the final results chart did:

| Samples identified correctly | Speakers |
|---|---|
| 4 of 4 | 64 |
| 3 of 4 | 9 |
| 2 of 4 | 3 |
| 1 of 4 | 2 |

**How to read this number:** each speaker's first sample was the reference for comparison and was also one of the four tested. Counting only the other three samples gives about 91%. All recordings were clear, with one speaker and no background noise, so results in a busy lab may be lower.

## Limitations

- **Noise and microphone quality** can affect both speech recognition and voice identification.
- **Voices change** with illness, stress and speaking style.
- **Voice imitation and cloning** remain a risk. The random sentence makes replay harder, but we did not measure resistance to attacks.
- **Privacy matters.** Voice recordings are sensitive, and some users may not want them stored.
- The project covers the app and the server. It does not include a physical door lock.

### What I would improve today

- Add a minimum similarity score, so an unknown voice is rejected instead of matched to the closest person
- Keep the reference samples separate from the test samples
- Test with background noise, replayed recordings and cloned voices
- Leave passwords entirely to Firebase Authentication and remove the password field from user profiles
- Publish the app on iOS

## Requirements

Android 12 or later, a dual-core 1.5 GHz processor, 2 GB of RAM, a microphone and an internet connection.

## Team

Developed by four Computer Science students at Qassim University.

| Member | Main areas in the project report |
|---|---|
| **Fatimah Sulaiman Al-Ghofaily** (team leader) | Database, system architecture, speech recognition, Firebase integration, data flow, class diagram, user requirements |
| **Rahaf Ibrahim Alkhalifah** | Voice identification with Deep Speaker, model testing, functional requirements, speech package review |
| **Fayha'a Raja Alharbi** | Flask integration, activity diagrams |
| **Hala Mhalle Alharbi** | Final interfaces, technical architecture, sequence diagrams, review of Azure, SIIP and VoiceMap |

**Supervisors:** Dr. Abdulqader Zaid S Almaymuni and Dr. Fahad Ali Alofi

## Reference

Li, C., Ma, X., Jiang, B., et al. (2017). *Deep Speaker: an End-to-End Neural Speaker Embedding System.* arXiv.
