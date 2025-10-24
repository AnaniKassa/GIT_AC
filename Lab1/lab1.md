# Assignment 1

# A- What are the company's motivators of migration to the cloud?
### I choose the Ottawa Hospital story, and they are motivated to Saving time and money through innovation.

# B- What questions will you ask to understand more about the company infrastructure?
1- The OH care about the disaster recovery by revamping it's IT Infrastructure in 2016  and has choosen Azure Cloud to do so. What platforms and environments the on-premises infrastructure is currently running?
2- What limit of data storage have they reached before deciding to move to Azure?
3-Before the Cloud solutions, what disaster recovery strategy was used ?


# C- Produce a RACI matrix for the migration stakeholders
R = Responsible
A = Accountable 
C = Consulted 
I = Informed 

| Task / Activity | Ottawa Hospital IT Team | Microsoft Azure | AirGate | Hospital Leadership |
|:-----------------------------|:-----------------------:|:--------------------------------:|:----------------------------:|:------------------:|
| Decide to move to cloud       | C          | I                     | C               | **A** |
| Check current systems & costs | **R**     | I                                | C                            | I                   |
| Set up cloud servers & tools  | C                       | **R**                            | **R**                        | I                   |
| Move data into cloud          | **R**                   | **R**                            | C                            | I                   |
| Test disaster recovery works  | **R**                   | C                                | **R**                        | I                   |
| Go-live with Azure backup     | **R**                   | **R**                            | C                            | I                   |
| Watch costs & improve system  | **R**                   | **R**                            | C                            | I                   |


# D- Describe the most likely migration approach that will suit the chosen company.
The OH would likely use two types of migration. First, migrate their resources over the cloud using the lift and shift migration , because the data are very sensible regards to storing patient's electronic health records (EHR). They just needs the underlying infrastructure (server, storage) and take care of the rest. Second, they would also need the refactor migration strategy as they may need to fix some data once the migration has been completed. 

# E- Produce a high level schedule for the migration process
Day1 - Analyze the existing infrastructure (1 week)
Day2 - Choose the right Cloud provider among all the existing (1-2 weeks)
Day3 - Get ready the on-premises data (1-2 weeks)
Day4 - Proceed with the lift and shift migration (2-3 weeks)
Day5 - Proceed with the refactor migration (2-3 weeks)
Day6 - Test and Validate the migration (1-2 weeks)

# F- What are the main decision criteria for the chosen company?
The OH was looking to reduce cost and had a less period of time to make accessible the data for their patient.

