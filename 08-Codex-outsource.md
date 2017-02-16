![](https://lh3.googleusercontent.com/-ftAiFMX-a5k/V5dnNjoFaqI/AAAAAAAAFxM/9uSnFpG22xUfbZcgGxX1cjPEE-Nat02WACCo/s2048/bannerDNA_outsource_02.jpg)
# Outsourcing general notes
Any data of each project physically exists on studio network drive.  
Each member of the studio team works with this drive only, no project data could be stored locally.  
To outsource any part of work we create FTP server with project copy on it with the same folder structure.  
**Outsource company should replicate studio folder structure on their own network drive exactly** and copy all necessary data from FTP to a corresponding location.  
**DO NOT CHANGE THE NAME of any file your work with**, the only part you can vary is [version](02-Codex-DNA#naming)!  
Software also should be matched to studio software list exactly.  
#### Data exchange general notes
Each department produce some data which need to be translated to other departments.  
In studio data transfer between departments occurs automatically with [Animation DNA tools](03-Tools).  
If for any reason outsource company do not integrated into studio pipeline it should output data manually according to a strict rules, which basically covers location and names of files for different data types. See details in "**Data exchange**" section for each department in [Projects specifications](#projects-specifications) part.
#### Data exchange workflow
General workflow for Maya files exchange:
- Primary studio creates Maya file with necessary data `<prefix_name_version.mb>`
- Primary studio upload file on FTP
- Outsource studio download file to a corresponding location
- Outsource studio save file with a new version `<prefix_name_version + 1.mb>`
- Outsource studio complete a task and save as many new versions as it need
- Outsource studio upload approved version on FTP `<prefix_name_version + n.mb>`
- Primary studio download file, save it as next version `<prefix_name_version + n + 1.mb>`  

#### Integration to studio pipeline
It is recommended for outsource studios to integrate to [Animation DNA](https://github.com/kiryha/AnimationDNA/wiki) pipeline more in depth, than just replicate folder structure. It can dramatically speed up production and simplify problem solving.

The minimum requirements for pipeline integration are:
- Access to [FTrack database](02-Codex-DNA#management-with-ftrack) of the project for outsource studio
- Using [DNA.rar](02-codex-dna#dna-archive) to create project folder with required data 

# Prepare data for outsource
#### Animation phase
See how to [create animation scene](02-Codex-DNA#creation-of-animation-scenes)
#### FX phase
See how to [create FX scene](02-Codex-DNA#creation-of-common-fx-scenes)

# Projects specifications
In this section located information specific for particular projects.
