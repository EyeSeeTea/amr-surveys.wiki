AMR Surveys is custom React App used by the Anti Microbial Resistance(AMR) team of WHO to survey countries across the world. 

Each Survey corresponds to a Program in DHIS. Either a Tracker Program or an Event Program. 

The react app generates a form for each survey by fetching the metadata of the program and creating a react "widget" for each element in the Program.
Some point to note about creating a survey form from program in the code: 

* Programs can either be Tracker Programs or Event Programs.
* Each Survey is called a Questionnaire in code. Questionnaire structure can be seen at https://github.com/EyeSeeTea/amr-surveys/blob/1119f145710ef03429904d5a6c159b564e765319/src/domain/entities/Questionnaire/Questionnaire.ts#L54
* Each Questionnaire has multiple stages, sections, rules. Questionnaires corresponding to Tracker Programs also have entity (which corresponds to TEA in DHIS) and  subLevelDetails(which stores the enrollmentid)
* The TEAs stage is called "Profile" stage across all surveys.
* Each Stage can be repeatable. If the stage is repeatable, then a new stage can be added using Add new button. The repeatable code logic can be found at : https://github.com/EyeSeeTea/amr-surveys/blob/1119f145710ef03429904d5a6c159b564e765319/src/domain/entities/Questionnaire/Questionnaire.ts#L327
* Each Questionnaire has multiple rules that correspond to program rules in DHIS. The code handles program rules and 








# PPS


Prevalence
