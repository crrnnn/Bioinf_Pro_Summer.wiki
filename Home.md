# Welcome to the Bioinf_Pro_Summer wiki!

### 14&15th July  
* went through the carpentry tasks.  
### 16th July 
* extracted features from dataset and created cross-validation sets for test and training. 
###  17th July 
* one hot encoding, bash script that creating a template project folder structure. For this part tried to use dictVectorizer() but didn't work, as far as I understood it takes only string keys, not string values.  
### 18th July 
* Literature research for required window size, window size of 19 or 21 gives the best results according to http://biomine.cs.vcu.edu/papers/CIBCB2006-1.pdf. So as a start picked 19 as window size.  
### 19th July 
* Started working on sliding window algorithm, explored more_itertools since it provides tools that yield windows of items from an iterable. Tried to write the algorithm with stagger as well but it creates only groups of 3 elements so wasn't applicable for 19 window size.  
### 20th July 
* Continued with the sliding window algorithm. 
* Started working with Spyder instead of atom and iPython since it provides everything in one window. 
* Functions from more_itertools didn't solve the padding problem which needed to be added in the beginning and end of each amino acid sequence in order to have more accurate results and not losing any aa-state information. So padding was added manually to the dictionary. After this step to create sliding windows, more_itertools.windowed was used which created windows of size 19 and after this more_itertools.flatten() was used to concatenate the one hot encoded amino acids in each window frame. Around this step found out that the .toarray function from the one hot encoder part was creating an extra set of square brackets in each list, this problem was solved by adding .reshape(21). To add the padding extend(), extendlist(), append() or add() functions didn't provide the required output instead '+' is used to add the padding. Also collapse() function was tried instead of flatten at first but it works in layers  (from top to bottom only, if no level specified it collapses everything to a single list) that's why  flatten() was used instead (in every each iteration) to be able to concatenate the lists in the required level. 
* Created train and test sets to train SVM using single sequence information, using sklearn.  
### 21st July 
* off-day  
### 22nd July
* Wrote a script to create separate fasta files for each protein that will be used for psi-blast
* Created a bash script to check different window sizes for the input (window sizes of 13 15 17 19 21 23 25 were checked)
* Downloaded uniref100 for psi-blast, installed blast as well. Tried to get an sample PSSM output file (in ASCII format) from BLAST website however files with ASCII format cannot be obtained from website anymore.
### 23rd July
* Created local database for psi-blast.
* Literature search for the optimum number of iterations and e-value
* Created a bash script to run psi-blast for all the protein files, saving psi-blast and PSSM output files separately.
* Start running psi-blast (overnight)
### 24th July
* Found out that each psi-blast (with 3 iterations) takes around 65 min :( Nightmare for 830 proteins!
* Decided to split the data and run the program on several computer via SU student account. 
* Due to time limitations considering to use uniref90 instead of uniref100 as well.  
### 25th July
* Give up on uniref100 and ran psi-blast with uniref90. In order to compensate the time lost with uniref100 ran the code in SU computers (proteins splitted into 10 batches) using the already available uniref90 local database. Psi-blast and PSSM files were ready and collected later at night.  
### 26th July
* Wrote a script to extract the information from PSSM files. PSSM files contain information of substitution matrices and frequency calculations. So data were splitted in to two and separate lists were prepared for SVM. Got some information from http://webs.iiitd.edu.in/raghava/gpsr/Protein_General_Modules.htm on how to normalize PSSM frequency results. Sliding windows were created for both lists each containing a padding of 20 since PSSM/psi blast results contain only 20 amino acids (no X). All information was collected in a new dictionary (pssm_dict) and states were called from the first dictionary (mydict) to create test and train sets for the PSSM result to train SVM. When program  was complete first tested with a small dataset and then it was run for different window sizes (13 to 25) overnight. Code was also modified to print the results in a text file for each window. Created a bash script to run the program with different window sizes. Pushed the final version to github.
### 27th July
* In the morning there wasn't any results yet so decided to run the program on several SU computers separately for each window size. To be able to have comparable results computers were checked to find the ones with same processors (lshw, cat /proc/cpuinfo, cat /proc/meminfo). Had to install more_itertools and anaconda to my SU account to be able to run the program.  
### 28th July
* Results were ready by the evening for all windows! 
* Check the warning "using -h 0 maybe faster"!  
### 29th July
* Off-day  
### 30th July  
* Wrote a script to plot the results of test scores and cross-validation scores of single sequence, multiple sequence substitution matrix and single sequence frequency matrix for all window sizes. Highest score was obtained from the multiple seq. substitution matrix of window size 19.
### 31st July
* Read the documentation and searched for literature to figure out how the parameters work and which values should be picked for grid-search to optimize the SVM. For the grid search required parameters should be added into a dictionary so that the GridSearchCV can do the calculations for each combination of parameters listed in the dictionary. Still couldn't figure out what values to use for each parameter... :/
### 1st August
* Found out that the scores i got when i ran the program on my computer were different than the ones obtained from SU computers. Even though the distribution of scores were similar, highest score for multiple sequence substitution matrix was obtained from window size 17 (on my laptop) instead of window size 19. 
* So as a start for the grid search decided to run the program with window sizes 17 & 19 again, changing the kernel parameters. Ran it on five different SU computers (same ones that used before) with sigmoid, poly, rbf, linear and precomputed. Got an error for the precomputed on ws 17 and didnt try for 19:
Traceback (most recent call last):
  File "parser.py", line 285, in <module>
    model.fit(train_A, train_C)
  File "/home/u2352/anaconda3/lib/python3.6/site-packages/sklearn/svm/base.py", line 164, in fit
    raise ValueError("X.shape[0] should be equal to X.shape[1]")
ValueError: X.shape[0] should be equal to X.shape[1]
* Also decided to try higher k k-fold validation since i used the default settings and have only 1 fold for cross validation.
### 2nd August
* Linear kernel is taking a lot of time, still waiting for the results. 
### 3rd - 10th Agust
* Dear diary, I know it's been a while... unfortunately last two weeks didn't go so well.
After getting the results for svc with different kernels, started digging into the parameters to make an grid search. The more I read the more I got confused, also not including the cross validation for datasets in at first and re-running everything everything all together (including grid-search for all window sizes with my whole dataset, well yes it was not a good idea time consumption wise) gave me just anxiety and frustration. For cross-validation tried 10K fold first but the dataset was too small for it so finally decided to use 5k cross validation. For this part created 3 separate scripts for single sequence, substitution matrix and frequency matrix based predictors to run them separately and obtain results faster. Besides running these, also started a grid search on kernel rbf with 5k validation for widow sizes 17 and 19 since rbf had the highest scores with 1k cv. Then I started  waiting to get the results, I was not mentally ok anymore, it was just stress and frustration and getting more and more confused with the classifier parameters... searched for papers and examples at least to find the suitable ranges, that was also tough to find some concrete information. Then i decided to move on to the random forest and decision tree classifiers. And yet more information loaded to my fried brain, and I guess I had kind of a break down, didnt't even wanna see my laptop, totally made up my mind to quit programming and promised my self not to do any coding after i'm done with this programme! Because programming makes me angry and anxious and it is not worthed.
So yeah sounds like a big self drama but thats how I felt that time and decided to take the first train to my friends place to have a week of and hopefully to calm down. 
### 10th - 17th August ===> No Stockholm / No project vacation! 
* To be continued.... 
### 18th August
* Finally had some energy to go back to work and check my results... 
Were there any results? No!!!!!
All my session on SU computers were ended before I could get any results! 
Once more I cried...
### 19th August
* Upset, frustrated and needed an immediate back-up plan!
### 20th August
* After discussing the issue with a classmate, decided to follow his idea and run the scripts on a 50% or even 25% dataset due to time constrains. So fixed code for a quarter size of a data set and started running it again (with different window sizes) on SU computers.
### 21 August
* Modified the script for for random forest, ran it for different window sizes, including a parameter optimization.
Random forest is amazing! It is super fast and doesn't give me the anxiety of waiting :)
For parameter optimization, after reading some documentation on skicit learn, decided to use randomsearchCV instead of gridsearchCV again due to time constrains. As it is mentioned on the website "http://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html#sklearn.model_selection.RandomizedSearchCV" "for randomizedSearchCV not all parameter values are tried out like GridSearchCV, but rather a fixed number of parameter settings is sampled from the specified distributions. The number of parameter settings that are tried is defined by n_iter. So this method probably will not provide the optimum parameters, but still allow me to to search for some hyper parameter combinations within the defined ranges in parameter dictionary. Less is better than nothing I would say. I wish I had more time to go through all the possible combinations of different parameters, using the whole data set :/
Also before finalizing my decision on randomsearchCV tried running the script only for one protein dataset both on random and grid search to see the difference on time consumption, unfortunately Grid search took way more time than randomized search. After finding the 50 proteins I can consider running random fores on full dataset actually.
### 22nd August
* Fixed the script for decision tree today, it was hard to find examples for the possible parameter ranges.
Wish there were some papers available just like the "How many trees in a random forest?" article.
### 23rd August
* Finalized the parameter ranges for optimization of decision tree, and ran it for all window sizes. Kept using randomized search for optimization. Also checked my SVC results, which were still running btw, and again found out that it didn't go much far. the last script running was calculating the scores and performing grid search on quarter dataset, for single sequence, substitution matrix and frequency matrix respectively, and by the end of the day I only had the results for single sequence. Again, decided to follow another strategy and started only checking for different kernels on different window sizes with quarter dataset, on separate computers again, to finish it faster. Rbf was done for all windows. Started linear before going to bed since it takes longer time.
* Dear diary, what is this "Warning: using -h 0 may be faster?" I keep having the same warning since the beginning. I asked google, classmates, collegues, stackoverflow, skitlearn, python etc. there is no information about it, seems like no one has experienced it before (i know that cannot be true, maybe it is not that important). But what is that -h stand for and how do I change the value?????
### 24th August
* Woke and found out all my ssh sessions were ended again. to be honest I can't get frustrated anymore, feels like universe doesn't want me to optimize my SVC... Is there an update or restart on lab computers every Thursday night btw? we will see whats gonna happen. maybe a randomized search for the rest of the parameters if can get at least the kernel results. it will be nice to have more results, i need to discuss in my report. fingers crossed ;) 
* and yes, dear diary, finally i managed to update you with the stories of my unsuccessful optimization attempts. yes i will also push everything to github as well, no worries.. Let me focus on the 50 proteins right now. It seems a bit complicated to be honest. Secondary structure file that i downloaded yesterday from PDB contains the dssp predictions and there are so many gaps within each amino acid sequences and it has 8 states. more to be fixed :/ 
* got a culled protein list from PISCES, to narrow down the options.
### 25th August 
Finally pushed everything that I have so far! Except the result files in my SU account...
### 25th - 30th August
Dear Diary, I managed to finalize my code to create model and save it and to use later on in the predictor. Yes finally  have a predictor now :) I testes it with smaller sets of my data set and then ran it on 50 proteins. according to my results so far I will keep using a PSSM based model with a random forest classifier due to  time and accuracies. It was hard to use a bash script in a python code, but i guess that was the only way to run psi-blast while running the pedictor. Universe cursing me on svm optimization is still on, I had to re-run everything when i realized that all my results are for only window size 19. now i have results for all kernels except linear, and im giving up on linear svm, it takes ages. now I also have code to analyze the results of my predictor as well, but it was really hard to fix the dssp file formats and my dear friend Dimitri helped me a lot by fixing the file format. I picked my 50 proteins randomly from pisces list btw, hope i picked good ones ;) I excluded the very shorts segments of peptides to avoid problems. SO yes, now i just need to make some good looking graphs to present my results and discuss them in the report. Wish me luck diary, i wanna finish the report today. Ohh i will also get the segment overlap scores from  http://proteinmodel.org/AS2TS/SOV/sov.html. i will copy my results from my su account and push them to the git account today as well.
### 31st August
Dear diary finally today is the last day, and I decided to change my model to svm, what am i doing!!! still need to plot some more graphs and finish the report, fingers crossed, yesterday i cancelled the linear kernel script,no one in this world can live long enough to obtain results from linear.   

### Final Note:  
Dear diary, cant believe that it is over... It was a though summer for both of us but in the end I learned a lot, and we both survived. Thanks for listening to me :) we had a lot of problems, but we managed, i wished that the last git push didn't create a problem and so a delay, but hopefully it will be fixed asap. Anyways take care, talk to you later :)
 
 
 
 

 



