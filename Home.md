# Plagiarism-Detection Program
A program that is designed to find the level of similarity between 2 text files. The algorithm used to perform the check is the [Jaccard Index](https://en.wikipedia.org/wiki/Jaccard_index "About Jaccard Index") algorithm.

## Motivation
This project was completed as part of a university-level Algorithms course for checking plagiarism.

### Future Motivation
I would like for this project to expand into a repository for holding other kinds of plagiarism algorithms, even those that encompass machine or deep learning, in the future.

## Project Structure
This project consists of several program files. The following list shows how data flows through the program, starting from the user.

### Core Algorithm: `Test.java`
This class takes in an entire directory of copied files and another directory of original files. It then iterates over each copied file and compares it against all original files. The resulting score is then stored in a CV file for viewing later.

### Whole File Checker `WholeFileChecker.java`
This class has a single static method `checkWholeFile()` that is called in every iteration of the `Test.java` file. It works by splitting the copied file into a list of sentences and comparing each sentence to the original text. The number of words plagiarized is returned for that sentence, and they are summed up for all the sentences. The resulting value is then divided by the total number of words in the copied string. This is the **percentage of plagiarized content**.