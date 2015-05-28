## Project: Know before your customer knows: Monitoring trends to predict failures in the cloud
##### Here, we explain the project in detail. Please feel free to use the code and deploy in Bluemix using your own account. 
**First things first: Lets set up your Bluemix accounts!**
http://ace.ng.bluemix.net
This will take care of your Sign Up and Log In into the Bluemix portal.

**Get to know our App**
This app is to demonstrate Real time production Log analysis for proactively finding problems in your cloud operations. Your web server logs and user's activity logs have critical information on system and user's behavior and must be used wisely to analyse and possibly predict failures such as:
* User visits and activities
* Potential hacking attempts
* Finding anomaly in the system usage metrics

#### Application architecture
![Application architecture](https://cloud.githubusercontent.com/assets/12015008/7864340/41d33978-0516-11e5-9c02-60b0459fa993.png)
#### Application Workflow
![Node red workflow](https://cloud.githubusercontent.com/assets/12015008/7864565/ca02dca8-0517-11e5-9161-a4492f443ffa.png)
##### Producers:
We are Cloud Data Services team and provide a suite of data and analytic services such as dashDB, DataWorks, Cloudant, BigInsight and more in IBM Bluemix PaaS. Developers use our services to quickly compose enterprise grade web and mobile apps. In the flow above, producers represent some of our production servers pushing the logs and error events to Kafka via a log producer app in real time. We are using two topics called Logging and Activity in this case. We have used Node-red platform in Bluemix to create a programming workflow. 

##### Producers API EndPoint: 
This is an app that provides API end point for producers to publish logs and events to Kafka. 
##### Kafka Event Hub: 
This event hub is a hosted service. We have also created a Node for the Node-Red platform so developers can easily flow the event and consume them at the same time. The npm package for the node can be found here: https://www.npmjs.com/package/node-red-contrib-kafka-node
You can just add this dependency in the package.json of your node-red folder and you will be all set.
##### Consumers: 
We have used dashDB to consume events and R statistical model to analyze and predict outcomes. dashDB is an analytic service used in Bluemix, it provides integrated R and R-studio environment for developers to perform In-app and In-database analytics. A dashDB node also exists in node-red environment so that you can easily consume data in the same application workflow.
Here are the results of some of the statistical analysis in R:
![Total # of visits per hour](https://cloud.githubusercontent.com/assets/12015008/7864798/1fc9cd9e-0519-11e5-8283-9b492c5a2413.png)
![Potential Hack Attempts](https://cloud.githubusercontent.com/assets/12015008/7864801/2402fb24-0519-11e5-8302-af86119aca01.png)
![Anomaly in Error Types](https://cloud.githubusercontent.com/assets/12015008/7864802/28254aea-0519-11e5-94f3-67220d5d2ae3.png)
##### Alerts & Notifications: 
Finally outcome of the statistical analysis can be used as an alert using Twilio. The service is also available in node-red. 