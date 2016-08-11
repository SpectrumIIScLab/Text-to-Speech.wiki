Hi, guys 
We shall be using this space to officially communicate ideas to further our research in TTS. 
I would like to begin by congratulating and Thanking Harshwin and Pavan for their efforts in building STRAIGHT based HTS systems for Kannada and Hindi. Thanks to their efforts we have a lot of interesting things that we can now pursue. With this, I promise to expose Harshwin and Pavan to a lot more involved signal processing, to the best of my ability. I would like to point out that we need to cover some more distance before this project can add flavor to all our resumes. 
:)

The goal for the period Aug-Sep will be to incorporate Riesz based Vocoder in place of STRAIGHT in the existing TTS synthesis systems for Kannada and Hindi (hopefully even Tamil). Before we do that, Here is the list of all the things we should be doing (Please communicate if you think I have missed some points or if you differ with this plan...it is necessary that all of us understand how the team is moving forward):

1. A solid documentation for installing TTS for a new language from INDIC TTS website from the raw materials given in the website - To be done by Pavan
2. Using the documentation created by Pavan, install HTS for Telugu, Malayalam, and any other language
       - will be done by Harsha, Jitendra and Karthika + finalize the documentation for Indic TTS installation 
3. Upload the raw materials and database + Documentation on our GITHUB / Webpage
       -- -To be done by Pavan and Harshwin
4. A thorough understanding of the nature of features passed into the HMM based TTS system using STRAIGHT
       - Types of features
       - Their dimensionality
       - How they are packaged in the .cmp files
       - how to replicate these steps for a new Vocoder (In place of STRAIGHT)
-------To be done by Anand
5. DNN based post-processing -----to be done by Anand
       -- Feed forward based auto-encoder for improving naturalness in STRAIGHT based HTS output
6. Introducing Riesz based Vocoder to Pavan and Harshwin
       ---this will be done by Harsha
7. Pitch - F0 extraction using Riesz + Efficient use of Coherence Gram --- To be done by Jitendra
8. Riesz based Synthesis - Nagraj + Jitendra + Karthika + Harsha
9. Incorporate Riesz Vocoder into existing HTS
       -- To be done by Pavan, Harshwin, Jitendra and Harsha
10. New approaches to vocoder design --- Karthika
11. DNNs for TTS -- Praveen Pokala