Welcome to the UBER-HCP-S4HANA wiki!

This App is Demo Logistic Extension App , We are using Uber as a logistic service provider and we have created Uber as a Service in HCP . This all service can be called from Abap stack .

Product Available
 https://flpportal-p1941877974trial.dispatcher.hanatrial.ondemand.com/sap/fiori/uberproduct/destinations/UBER/v1/products?latitude=12.9930572&longitude=77.71397999999999
Method Get , Authorization Token {Access Token}

Check Uber Cab Arround you
https://flpportal-p1941877974trial.dispatcher.hanatrial.ondemand.com/sap/fiori/ubercheck/destinations/UBER/v1/estimates/time?start_latitude=12.993025699999999&start_longitude=77.7140012
Method Get , Authorization Token {Access Token}

Trip History
https://flpportal-p1941877974trial.dispatcher.hanatrial.ondemand.com/sap/fiori/ubertrip/destinations/UBER/v1.2/history?limit=50
Method Get , Authorization Bearer {Bearer Token}

profile Information
https://flpportal-p1941877974trial.dispatcher.hanatrial.ondemand.com/sap/fiori/uberprofile/destinations/UBER/v1/me
Method Get , Authorization Bearer {Bearer Token}

Uber Ride Request to get Request ID
https://flpportal-p1941877974trial.dispatcher.hanatrial.ondemand.com/sap/fiori/uberride/destinations/UBERSANDBOX/v1/requests
Method Post , Authorization Bearer {Bearer Token} , post parameter {start latitude and longitude}

TO Manupulate the Status
https://flpportal-p1941877974trial.dispatcher.hanatrial.ondemand.com/sap/fiori/uberride/destinations/UBERSANDBOX/v1/sandbox/requests/{request_id}
method Put ,  Authorization Bearer {Bearer Token} , put parameter {status}

To get Current Book
https://flpportal-p1941877974trial.dispatcher.hanatrial.ondemand.com/sap/fiori/uberride/destinations/UBERSANDBOX/v1/requests/current
method get ,  Authorization Bearer {Bearer Token}

