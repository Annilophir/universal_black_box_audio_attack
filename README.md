# Black-Box Universal Adversarial Attack on Automatic Speech Recognition Systems for Maritime Radio Communication Using Evolutionary Strategies

## Abstract

This project studies the design, implementation, and evaluation of a new universal adversarial attack targeting automatic speech recognition systems in a black-box setting. 
A genetic algorithm optimizes universal perturbations consisting of short noise bursts that cause mistranscriptions by balancing text similarity (character error rate) and perceptual audio similarity (Mel energy distance) to keep the noise minimally intrusive. 
Experiments are conducted on the models Wav2Vec 2.0 and OpenAI's Whisper using the standard English Librispeech dataset and a synthetic maritime radio communication dataset that contains more homogeneous data to investigate the attack's performance under varying parameters such as noise volumes and the number of audio files in the training set. 
We expose vulnerabilities in state-of-the-art ASR systems and the risks of attacks on safety-critical applications, such as maritime radio communication. 
We demonstrate that our attack is highly successful, and even an attack trained on a single input works universally. Whisper proves to be more robust against these attacks. 
We find that universal perturbations generalize better when trained on data more similar to the test set. 
A semantic defense is developed that presents a novel way to detect the attack. 
To our knowledge, our work represents the first universal black-box attack against ASR models.

## Code

The attack implementation can be found in the files 'universal_black_box.ipynb' (for Librispeech) and 'universal_black_box_maritime_data.ipynb' (for the synthetic SMCP dataset). All experiments are saved in the folders 'wav2vec_experiments' and 'whisper_experiments'. 
The clean data is analyzed in the files 'analysis_data_clean.ipynb' and 'analysis_data_clean_maritime.ipynb'. The custom maritime dataset can be found in the folder 'data_maritime_synth'. The Librispeech dataset can be downloaded using the file 'download_librispeech.ipynb'. 
The attack is analyzed in the files 'analyze_noise.ipynb' and 'analyze_individual.ipynb'. All figures from the analyses are saved in the folder 'figures'. 

The data from the subjective listening test is saved in the file 'human_noise_data.xlsx' and analyzed in the file 'human_asr.ipynb'. 

The defense implementation can be found in the file 'semantic_defense.ipynb'. The transcripts that are used to train and test the defense can be found in the folder 'transcripts'. 
