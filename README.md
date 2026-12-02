# Hi, I'm Allen

I'm studying Data Science at UC San Diego. Outside of class I build iOS apps, mostly for people I actually know, and lately a lot more data and ML projects with the clubs I'm in.

## What I've built

**[SpeakUp](https://github.com/sux005/DS3_SpeakUp)** ([try it](https://ds3speakup.vercel.app)) · 2nd place at DS3's fall project showcase
A practice tool for presentations. You record a talk and it scores your speed, filler words, and pauses from 0 to 4, then gives you coaching on what to fix. I worked on the backend with four teammates: Amazon Transcribe for the transcript (it keeps the um's and uh's that Whisper cleans out), Step Functions to run the pipeline after upload, and Bedrock for the feedback. I also did the research behind the scoring, pulling the cutoffs from published studies on speaking rate, fillers, and pauses.

**[Matching English and Chinese Sermons](https://github.com/allenlong2007/bilingual-sermon-analysis)**
I transcribed 29 hours of my church's English and Chinese podcasts with Whisper, then tested whether multilingual embedding models could match each English episode to its Chinese version without translating. The best one got 34 of 35. Python, pandas, scikit-learn, sentence-transformers.

**[拾穗 SJCA](https://github.com/allenlong2007/ChurchApp)** ([App Store](https://apps.apple.com/us/app/%E6%8B%BE%E7%A9%97-sjca/id6814304145))
An English and Chinese app for my church to stream and download sermons, hymns, and videos. I built and shipped it on my own, including getting it through App Store review. New content goes live without an app update, through a small Python tool I wrote that publishes to Firebase.

**[CalendarApp](https://github.com/allenlong2007/CalendarApp)**
My daily calendar on iPhone and Mac. It started as a website, and I rebuilt it natively so it could have widgets, Lock Screen info, and Siri. It uses Apple's EventKit for real events and SwiftData for everything else.

**[Poker Preflop](https://github.com/allenlong2007/poker-preflop)**
A heads-up poker bot I've been treating as a data science project, using eval7 for hand equities and a CFR solver for strategy, with a lot of experiments along the way.

## Tools I use

Swift, SwiftUI, Python, pandas, scikit-learn, SQL, Java, JavaScript, TypeScript, C#, AWS, Firebase, Git, Xcode

## Right now

Finishing my first quarter at UCSD. I'm a research assistant with RAIN's BioData Initiative and building interactive lecture notes with the AI Collective. I speak English and Mandarin.

Reach me at allenlong2007@gmail.com.
