###**Motivation:** 

This script was created to be able to date-match clinical data (both item-level and summary scored) stored on Selkie and download in the form of a CSV. 

###**Requirements:**

In order to run this script successfully the user must have access to the selkie redcap server and to the project titled "Wolf Satterthwaite Repository". They must request a token for the project and create a .redcap.cfg~ folder in their user folder on monstrum which houses the token and the project name, allowing for API access to the project and the data housed within it.

Example of .redcap.cfg~:  
project,token  
Wolf Satterthwaite Repository,******DAD9D4A4827D3C25123A073C30

###**Script Overview (version 3.4):**

/import/monstrum2/Users/adaldal/collapse_redcap_data_across_forms_v3.4.R

It has two main function: 
 * Date-match clinical data collected across Wolf/Satterthwaite studies and match to a user-provided date
 * Allow for specification of the date-matched data based on NA ratio and date range

###**Usage:**
`/import/monstrum/Applications/R3.1.2/bin/R --file=/import/monstrum/Users/adaldal/collapse_redcap_data_across_forms_v3.4.R --slave --args "Wolf Satterthwaite Repository" "1500" "/import/monstrum/Users/adaldal/exmottrait_75.csv" "/import/monstrum/Users/adaldal/dwexmottrait_75.csv" .8 "studyenroll" "diagnosis" "demographics" "newfranksummary" "exmotstate" "exmottrait"`


1. **Wolf Satterthwaite Repository** -- name of project on redcap Selkie server
2. **1500** -- maximum date range allowed between the date provided and the date of data being pulled in days 
3. **/import/monstrum/Users/adaldal/exmottrait_75.csv** -- CSV with a column of bblids and column of dates (yyyymmdd format) with no headers
4. **/import/monstrum/Users/adaldal/dwexmottrait_75.csv** -- path and name of output CSV
5. **.8** -- ratio of data to NAs (ex. .8 allows for data with NAs composing 20% or less of total amount of cells associated with the procedure)
6. **demographics** -- procedure that needs to be pulled from Selkie and date-matched 


**NOTE:** You must **ALWAYS** specify "demographics" as a procedure to be pulled; failing to do so will result in error and no ouput

This script sources /import/speedy/scripts/hopsonr/R_utilities/redcap_read_rdh.R in order to pull data from the redcap server in batches currently set at a size of 10,000 records per batch with a five second inter-batch delay.

###**Background Information:**

The "Wolf Satterthwaite Repository" project on redcap houses both item-level and summary-scored data across all Wolf/Satterthwaite studies (Day2, FNDM, FNDM2, Effort and Nodra). The procedures of studyenroll, scanids, diagnosis, occupation and medication are their own independent procedures and are not part of demographics procedure (decision made circa 2015 by Wolf Lab). All procedures are defined in the project data dictionary on redcap.

In order for the script to pull the most up-to-date item-level and summary scored data, the following several steps **MUST BE FOLLOWED** prior to the running of this script:

1. Item-level data collected for currently active studies (ex. Nodra and Effort) must correctly formatted and imported into the "Wolf Satterthwaite Repository" on selkie.

2. The script /import/monstrum2/users/adaldal/WOLFSATT_summaryscorecalcs_2016011.R must be run. This script calculates summary scores for all scales, however can be edited to calculate only scales administered in certain studies by commenting out certain sections of code. This script also sources the script /import/monstrum/Users/adaldal/Franken_SPACE_5-4-15.R which is necessary before calculating Franken summary scores due to the fact that these scores come from several different versions/formats (nsrs, franken and franken adol) that need to be properly sorted before the summary scores can be calculated.

3. All CSVs that are output from the above script need to be correctly formatted and uploaded into the "Wolf Satterthwaite Repository" on the selkie. The output destination of the CSVs can be manually edited inside of the script itself.

###**Example Call:** 

Downloading and date-matching one procedure (in this case Franken summary scores)

`/import/monstrum/Applications/R3.1.2/bin/R --file=/import/monstrum/Users/adaldal/collapse_redcap_data_across_forms_v3.4.R --slave --args "Wolf Satterthwaite Repository" "1500" "/import/monstrum/Users/adaldal/exmottrait_75.csv" "/import/monstrum/Users/adaldal/dwexmottrait_75.csv" .8 ""demographics" "newfranksummary" `

Downloading and date-matching multiple procedures (in this case Franken summary scores, diagnosis and medications)

`/import/monstrum/Applications/R3.1.2/bin/R --file=/import/monstrum/Users/adaldal/collapse_redcap_data_across_forms_v3.4.R --slave --args "Wolf Satterthwaite Repository" "1500" "/import/monstrum/Users/adaldal/exmottrait_75.csv" "/import/monstrum/Users/adaldal/dwexmottrait_75.csv" .8 ""demographics" "newfranksummary" "diagnosis" "medications" `

