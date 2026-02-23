# matlab-voice-recognition-fft


A signal processing application designed to recognize and verify individuals based on the unique characteristics of their voice.

##  Overview
[cite_start]This project focuses on **Speaker Recognition**, a subfield of voice technology that analyzes *who* is speaking rather than *what* is being said[cite: 31, 32]. [cite_start]By extracting biometric features like pitch and energy levels, the system can grant or deny access, making it an effective tool for securing sensitive environments like offices or personal devices[cite: 28, 34, 41].

##  Key Features
* [cite_start]**FFT-Based Feature Extraction:** Converts voice signals from the time domain to the frequency domain for efficient analysis[cite: 47, 48, 82].
* [cite_start]**Automated Voice Training:** Scans a directory of `.wav` files to build a feature database of known users[cite: 71, 74, 92].
* [cite_start]**Real-time Identification:** Matches test audio against the database and identifies the matching file number/user[cite: 26, 42, 80].
* [cite_start]**Visual Verification:** Generates comparative plots of Time vs. Amplitude and Frequency spectra (Pitch) for both test and trained samples [cite: 140-158].

##  Methodology
The system is divided into three primary functional modules:
1. [cite_start]**Voice Training:** Processes pre-recorded samples and saves extracted pitch values to a `database.mat` file[cite: 70, 74, 101].
2. [cite_start]**Voice Feature Extraction:** Uses the Fast Fourier Transform (FFT) to find the maximum frequency component (dominant pitch) of an audio signal [cite: 81-85].
3. [cite_start]**Voice Testing:** Compares the features of a new input against the database using a distance-based classification algorithm[cite: 75, 78, 122].

##  Technical Stack
* [cite_start]**Software:** MATLAB [cite: 5]
* [cite_start]**Algorithms:** Fast Fourier Transform (FFT), Discrete Fourier Transform (DFT) [cite: 45, 48]
* [cite_start]**Signal Types:** `.wav` (Monophonic audio) [cite: 93, 168]

##  Results
[cite_start]The system successfully differentiates between various speakers by identifying the unique "Pitch Maxima" of their vocal signals[cite: 168, 170]. 
* [cite_start]**Matched:** Returns the identified user's file number and displays matching waveforms[cite: 170, 171].
* [cite_start]**Unmatched:** Capable of returning "Access Denied" if no database entry meets the similarity threshold[cite: 175].

##  Future Enhancements
* [cite_start]Implementing **Mel-Frequency Cepstral Coefficients (MFCC)** for higher accuracy in noisy environments[cite: 56, 60].
* [cite_start]Integration with a physical hardware lock or alarm system for real-world security[cite: 178, 179].
* [cite_start]Expanding to text-independent speaker identification using Deep Learning/CNN models[cite: 185, 186].

---
[cite_start]**Developed by:** Habeeban Memon [cite: 6]
[cite_start]**Course:** Signals and Systems, Sukkur IBA University
