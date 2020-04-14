> "Not everyone wants a new deployment or release on an hourly, daily, or weekly basis. Some of us like stability and want to control when things change."
> 
> -Raj
## Requirements
- New deployments shall have automatic rollback mechanism
- The system shall periodically do functional end to end tests on itself and rollback upon failure if a previous version is available
- The leader shall be trained and tested on their training for doing updates
- A new deployment starts with an update by the leader
- Three random crew members are assigned to go fetch the latest version of the application binary
- A person must complete training and training testing before doing a deployment
- A person can decline and another crew member is randomly chosen from who is left in the crew
- To get to the latest version of the application, each subsequent release must first be deployed
- If a person does not complete the task within a week a new member is randomly chosen
- If a person uploads the wrong binary or the checksums do not match everyone is notified
- The upload process shall be very simple and only require to upload a single file
- Upon a deployment being completed everyone shall be notified of what has changed

![Wilson, will you please deploy our latest release to staging? Wilson?!??!?](https://i.imgur.com/no5ai5j.jpg)