### Table of Contents
* [Database contents](#database-contents)
* [Goals](#goals)
* [Future considerations](#future-considerations)

### Database contents
  - Disorders (from the DSM-5)
  - Indicators (signs and symptoms from the DSM-5, behaviors)
  - Dimensions (frequency, duration, intensity, etc.)
  - Technologies (sensors, apps, games, etc.)
  - Questions (in mental health assessments)
  - Responses (to mental health assessments)
  - Tasks (performance-based assessments)
  - Domains (cognitive/emotional categories)
  - Publications (from PubMed)

### Goals

#### 1. Create a comprehensive, adaptive, online mental health assessment tool
  - Create a repository of thousands of mental health questions from established questionnaires in our database (DONE).
  - Derive a comprehensive set of unique (non-redundant) questions.
  - Rank the most informative questions related to mental health with respect to a representative sample population, such as our [Healthy Brain Network](healthybrainnetwork.org) participants. 
  - Much as you can build your own personality profile using an online questionnaire, we want to build an [adaptive questionnaire](https://matter.childmind.org/m3q) to help you build your own mental health profile.
  - As people fill out the adaptive questionnaire (patients, Healthy Brain Network participants, or online users), the corresponding norms could be updated, and dynamically generated to represent a population similar to future respondents.

#### 2. Build an online mental health recommendation resource
Someone visiting the online resource could take the adaptive questionnaire (#1) and be directed to relevant specialists, referral programs, community initiatives, support groups, links, publications, or technologies.

#### 3. Provide an online mental health researcher resource
This use case is related to #2 above, but for researchers looking for relevant publications, collaborators, questionnaires, or technologies for their research.  Ideally, they could perform a query to see if there are any publications relating a disorder to the use of a technology, or to find people who are using a technology for probing a given symptom, etc.

#### 4. Relate wearable device or app data to questionnaires or symptoms
As we collect sensor/app data from patients or study participants, we can examine the relationship among these data and the individuals' responses to our questionnaire (#1).

#### 5. Discover new classifications of disorders and make predictions
If someone were to take an adaptive questionnaire (#1), their pattern of responses should be matched against the patterns of responses of thousands of others to make predictions about outcomes for different therapies, including use of different technologies.

### Future considerations
  - [Mindlogger](https://matter.childmind.org/mindlogger.html): our data collection / survey platform
  - Ranking/rating technologies or projects
  - [Experiment Factory](https://expfactory.github.io/experiments/) integration
  - [Choose Your Own Adventure](https://github.com/ChildMindInstitute/mhdb/wiki/Text-based-adventure-games)
  - UX Personae
