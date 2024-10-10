Welcome to EPP622, Fall 2024!
--------------------------------------

[Syllabus Version 1](https://docs.google.com/document/d/1-FMBLeK94SaN2WR3EV2tai4k7xH_i_bF/edit?usp=sharing&ouid=117671002449312371819&rtpof=true&sd=true)

## Quick Log In
```
ssh username@sphinx.ag.utk.edu
```
Isaac info:
* Project: ISAAC-UTK0318
* qos=class
* partition=condo-epp622
```
ssh youruserid@login.isaac.tennessee.edu
cd /lustre/isaac/proj/UTK0318
```

## Quick Schedule

  |   |   | Topic | Class Format
-- | -- | -- | -- | --
1 | Tuesday | August 20 | Command Line I | In person and recorded.
2 | Thursday | August 22 | Command Line II | In person and recorded.
3 | Tuesday | August 27 | Command Line III | In person and recorded.
4 | Thursday | August 29 | Command Line IV | In person and recorded.
5 | Tuesday | September 3 | Command Line V | In person and recorded.
6 | Thursday | September 5 | No new material. | Optional work on Test 1 in class.
7 | Tuesday | September 10 | Short Read Variation I | In person and recorded. TEST 1 Due at midnight.
8 | Thursday | September 12 | Short Read Variation II | In person and recorded.
9 | Tuesday | September 17 | Short Read Variation III | In person and recorded.
10 | Thursday | September 19 | Short Read Variation IV | In person and recorded.
11 | Tuesday | September 24 | Short Read Variation V | In person and recorded.
12 | Thursday | September 26 | No new material. | Optional work on Test 2 in class.
  | Tuesday | October 1 | No new material. | Optional work on Test 2 in class.
13 | Thursday | October 3 | ISAAC | In person and recorded. TEST 2 Due at midnight.
14 | Tuesday | October 8 | No Class | Fall Break
15 | Thursday | October 10 | ISAAC | In person and recorded.
16 | Tuesday | October 15 | Long Reads I | In person and recorded.
17 | Thursday | October 17 | Long Reads II | In person and recorded. Project proposal due at midnight.
18 | Tuesday | October 22 | Long Reads III | In person and recorded.
19 | Thursday | October 24 | Long Reads IV | In person and recorded.
20 | Tuesday | October 29 | No new material. | Optional work on Test 3 in class.
21 | Thursday | October 31 | No new material. | Optional work on Test 3 in class.
22 | Tuesday | November 5 | No Class | Election Day
23 | Thursday | November 7 | No new material. | Optional work on project in class. TEST 3 Due at midnight.
24 | Tuesday | November 12 | No new material. | Optional work on project in class.
25 | Thursday | November 14 | No new material. | Optional work on project in class.
  | Tuesday | November 19 | No new material. | Optional work on project in class.
26 | Thursday | November 21 | No new material. | Optional work on project in class.
27 | Tuesday | November 26 | FINAL PROJECT PRESENTATIONS | In person. Attendance required.
28 | Thursday | November 28 | No Class | Thanksgiving
29 | Tuesday | December 3 | FINAL PROJECT PRESENTATIONS | In person. Attendance required.

[[OIT Bioinformatics Symposium and Isaac Trainings]]
(Not required, just here for your information or if you want to get a jump start)


## Full Schedule

[[Classes 1-6]] - Intro to command line

### Class 7. Tuesday September 10 - Loops, Read QC and trimming
* In person and recorded.
* [Slides](https://docs.google.com/presentation/d/1bsWqlUG8I8OXatGz49d3zsKJJzSJ47YbFsC0ahNPzEs/edit#slide=id.g2fdd507d6a1_0_355)
* [For Loop Anatomy](https://docs.google.com/presentation/d/1q2tfGsw-rDijGA9ziXc8mp1meoUJyHwN/edit?usp=share_link&ouid=105960712942671410972&rtpof=true&sd=true)
* [Lab - For Loops](https://swcarpentry.github.io/shell-novice/05-loop.html)
* Suggested Reading/Viewing
  * Stoler and Nekrutenko 2021 [Sequencing error profiles of Illumina sequencing instruments](https://academic.oup.com/nargab/article/3/1/lqab019/6193612)
  * Video [Intro to Sequencing by Synthesis](https://www.youtube.com/watch?v=fCd6B5HRaZ8) - From Illumina
* [Class 7 Recording](https://utk.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=3d4c817e-189a-44e6-a1d8-b1e7014eaaf1)


### Class 8. Thursday September 12 - For loops and Quality check
* In person and recorded.
* [Slides](https://docs.google.com/presentation/d/1yudck9OB-04D8aGgRJEYsxPIZTobkuoPPT7NlIxcVyg/edit#slide=id.g155eaffb84a_0_694) - Read Mapping and secure copy
* [Video of lecture](https://utk.instructuremedia.com/embed/ac589b1f-82a1-481a-9239-23a30e1555c6) - Because we are a bit behind on the labs, we'll do lab only in class. Please plan to review the slides and watch the lecture.
* [Lab - For Loops continued](https://swcarpentry.github.io/shell-novice/05-loop.html)
* [Lab - Read QC and trimming](https://github.com/mestato/EPP622_2024/wiki/Lab:-Short-read-variation-I-%E2%80%90-Read-QC-and-trimming)
* [Video of lab](https://utk.instructuremedia.com/embed/06be446e-303e-4a6e-bfb2-3440e1c15af9)

### Class 9. Tuesday September 17 - Read trimming and mapping
* In person and recorded.
* [Slides](https://docs.google.com/presentation/d/1yudck9OB-04D8aGgRJEYsxPIZTobkuoPPT7NlIxcVyg/edit#slide=id.g155eaffb84a_0_694) - Read Mapping and secure copy
* [Video of lecture](https://utk.instructuremedia.com/embed/ac589b1f-82a1-481a-9239-23a30e1555c6) - We will be going through trimming and read mapping labs in this class so not a bad idea to go through this lecture video if you haven't already
* [Lab - Read QC and trimming continued](https://github.com/mestato/EPP622_2024/wiki/Lab:-Short-read-variation-I-%E2%80%90-Read-QC-and-trimming)
* [Lab - Read mapping](https://github.com/mestato/EPP622_2024/wiki/Lab:-Short-read-variation-II-Read-mapping-and-Loops)
* [Class Recording](https://utk.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=b4a4e291-1d2f-40e9-a29b-b1ee014faa1b)

### Class 10. Thursday September 19 - Variant calling
* In person and recorded.
* [Slides on Project Organization](https://docs.google.com/presentation/d/1iDAPbcq44WUxX3NFBjFCUqyiyA7Fu1dAUf9hzMRoT9A/edit#slide=id.g14929233511_0_124)
* [Slides on Variant Calling](https://docs.google.com/presentation/d/1aUn9S8e3NeKc5rpIudZMALSDuWROfJ5t5Vn8RU2p0kE/edit#slide=id.g156938ca582_0_1211)
* [Lab - Variant Calling](https://github.com/mestato/EPP622_2024/wiki/Lab:-Short-read-variation-III-Variant-calling-with-GATK)
* Reading
  * Old but a good overview -  A beginners guide to SNP calling from high-throughput DNA-sequencing data [Altmann et al 2012](https://link.springer.com/article/10.1007/s00439-012-1213-z)
  * Deep Variant may be a better option than GATK - Comparison of GATK and DeepVariant by trio sequencing
[Lin et al 2022](https://www.nature.com/articles/s41598-022-05833-4)
  * [More on the GATK pipeline we are using](https://gatk.broadinstitute.org/hc/en-us/articles/360035535932-Germline-short-variant-discovery-SNPs-Indels)
* [Class Recording](https://utk.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=2a8fb45e-cb8b-449e-b5f7-b1f00149fa3d)

### Class 11. Tuesday September 24 - Variant impact
* In person and recorded
* [Slides on Data Management](https://docs.google.com/presentation/d/1txiz0w5861DrN_Bfo2wwnN-GYKZIzgGix2e-N-pHOVw/edit#slide=id.g14929233511_0_148)
* [Slides on GBS and vcf file format](https://docs.google.com/presentation/d/1wBxHWb1JSrjGwiv7ZoSkf_Ctxk-rnvCO9XS6U_RjEyQ/edit#slide=id.g156938ca582_0_1438)
* Github Markdown Resources for Test #2
    * How to use Github Wiki - [Recording](https://utk.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=8f91253f-5e66-469c-8e27-b1f4014fa9cf)
    * [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [Class Recording](https://utk.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=3d33f66f-6a92-4f3d-a1f1-b1f5014a47c7)
* The above recording has poor sound quality for the lab. Please try to work thorugh the wiki directly or consider going through the similar (but not identical!) [lab recording from 2022](https://utk.instructuremedia.com/embed/2e64925e-df99-44ca-b5c4-79a389be2d8a)

### Class 12. Thursday September 26 - Going over students' questions regarding test 2
* [Class recording](https://utk.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=11d27a2c-4e74-4f8c-b45b-b1f7014ddae3)

### Class 13. Tuesday October 1 - Help Session for Test #2 (Run through of IGV and various discussions)
* [Class Recording](https://utk.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=5dc360bf-0941-4b03-9247-b1fc0148bffb)

### Class 14. Thursday October 3 - Introduction to ISAAC-NG
* In person and recorded. TEST 2 Due at midnight.
* [Lab: ISAAC‐NG Intro](https://github.com/mestato/EPP622_2024/wiki/Lab:-ISAAC%E2%80%90NG-Intro)
* [Slides](https://drive.google.com/file/d/1CCXVjL6Eg7AtffZRVcjQGoebFOvOAMax/view?usp=sharing)
* [Class Recording](https://utk.instructuremedia.com/embed/bfc078fa-a804-4cdc-b29b-e606c6f93142)

### Class 15. Thursday October 10 - ISAAC‐NG Continued
* In person and recorded.
* [Lab: ISAAC‐NG Continued](https://github.com/mestato/EPP622_2024/wiki/Lab:-ISAAC%E2%80%90NG-Continued)
* [Class Recording](https://utk.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a89f075b-0562-41ad-b842-b2050170770d)