## 19.10.2021
### Database schema
When discussing the database, we agreed on three main tables. One for `sample` enumeration, one for `raw_data` storage, and one for experiment metadata. For the metadata table, we agreed on 8 columns + 3 tbd columns for future use:

* `name`
* `date`
* `sample`
* `oxidation_time`
* `raw_data`
* `rating`
* `comments`
* `manually_approved`
* `tbd1`
* `tbd2`
* `tbd3`

### Technologies
We agreed to use R for AI/ML experiments, and Python+Node for server backend/frontend respectively.
Servers will run MySQL for storing experiment data.
Experiments will be fed `raw_data` instead of peaks.

### Future Tasks
* What's a good sample? What's a bad sample? How do we decide? (1-10, 1-5, 0/1, oxidation level)
* Set up servers: 1 for frontend, 1 for backend.
* Index the existing experiments to the database. To do that, we will add a .txt file to the root of the experiment folder, documenting all available metadata. After that, a python script will run and automatically add all the experiments to the database.
* Send 10 experiments to Saro for review.

### Participants
* Wiesman Zeev, Prof
* Abramovich Zhana, PhD
* Campisi-Pinto Saro, PhD
* Osheter Alex
* Osheter Tatiana


## 2.11.2021
### Summary
We went over a small sample of NMR results, how they are structured and what is their meaning. A demonstration took place showing (from start to finish) how T2 is calculated for canola oil. From the following discussion we agreed on our tasks for the next meeting:

### Future Tasks
* Finish logistics on setting up a server - 1TB
* Start new oxidation experiments for database - initial goal is 100 different samples (all with T1/T2/2D)
* Rebuild the backend API.
* Build the frontend website.

### Participants
* Wiesman Zeev, Prof
* Campisi-Pinto Saro, PhD
* Ashkenazi Hen
* Osheter Alex
* Osheter Tatiana
* Yotvat Meiron