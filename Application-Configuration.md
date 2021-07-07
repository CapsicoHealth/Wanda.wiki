The main application file is called WebBasics.config.json and looks like this:
```json
{ "email": { "smtp":"smtp.office365.com:587:starttls"
            ,"userId":"notifications@capsicohealth.com", "pswd":"Notif00xx??"
            ,"maxCount": 1000
           }
 ,"sessionConfig": {
        "loginOrResetAttempts": 5
       ,"withinMins"         : 3    // ...Within a maximum number of minutes...
       ,"lockForMins"        : 1    // ...Causes login to be locked for some number of minutes.
       ,"failedLoginCycle"   : 3    // If the login fails after 3 such cycles...
       ,"lockForeverDays"    : 9999 // ...Lock account for number of days. 
       ,"resetCodeExpiryMins": 10   // Reset password token expiry timeframe in minutes.
       ,"passwordExpiryDays" : 730  // Password expiray timeframe in days.
       ,"maxPswdHistory"     : 5    // Number of passwords to keep in history to prevent reuse.
   }
 ,"passwordRules": [
     {"rule":".{8,}"    , "description":"A minimum of 8 characters." }
    ,{"rule":".*[A-Z].*", "description":"At least one uppercase character." }
    ,{"rule":".*[a-z].*", "description":"At least one lowercase character." }
    ,{"rule":".*\\W.*"  , "description":"At least one non alpha-numeric character." }
    ]
 ,"hostName": "https://localhost:8443"
 ,"appName": "Capsico"
 ,"appPath": "/web"
 ,"homePagePath": "/apps/home.jsp"
  
 ,"resetEmailText": ["<p>Hello,</p>"
                    ,"<p>A password reset was requested from your CapsicoHealth account. If you have not done this, please contact your "
                    ,"administrator immediately. Otherwise, please click on the link below to reset your password. This code will remain "
                    ,"valid for 60 minutes.</p>"
                    ]    
 ,"inviteEmailText": ["<p>Hello,</p>"
                     ,"<p>You have been invited to join the CapsicoHealth application.</p>"
                     ]
 ,"lookAndFeel": {
     "pageTitle"         :"Welcome To CapsicoHealth"
    ,"pageTitlePostLogin":"Welcome To The CapsicoHealth Platform"
    ,"logoSmall"         :"/static/img/CapsicoLogo.full.png"
    ,"logoSmallPostLogin":"/static/img/CapsicoLogo.full.png"
    ,"logoBig"           :"/static/img/CapsicoLogo.full.png"
    ,"logoBigPostLogin"  :"/static/img/CapsicoLogo.full.png"
    ,"poweredBy"         :"Powered by <IMG src=\"/static/img/CapsicoHealth.small.png\">"
    ,"copyright"         :"Copyright &copy; 2015-%%CURRENT_YEAR%% CapsicoHealth Inc."
   }
 ,"lookAndFeel-cardia": {
     "pageTitle"         :"Welcome To Healthy Cardia"
    ,"pageTitlePostLogin":"Welcome To The Biotronik Biomonitor Manager"
    ,"logoSmall"         :""
    ,"logoSmallPostLogin":"/static/img/logos/biotronik_logo.png"
    ,"logoBig"           :"/static/img/usa.png"
    ,"logoBigPostLogin"  :"/static/img/logos/biotronik-large.jpg"
    ,"poweredBy"         :"Powered by <IMG src=\"/static/img/CapsicoHealth.small.png\"> Cohort Manager"
    ,"copyright"         :"Copyright &copy; 2015-%%CURRENT_YEAR%% CapsicoHealth Inc."
    ,"overrideCssFile"   :"/static/css/overrides/biomonitor.css"
   }
 ,"lookAndFeel-asthma": {
     "pageTitle"         :"Asthma Pilot Project"
    ,"pageTitlePostLogin":"Highmark Asthma Pilot Project"
    ,"logoSmall"         :""
    ,"logoBig"           :"/static/img/usa.png"
    ,"logoBigPostLogin"  :"/static/img/maps/pennsylvania-county-map.gif"
    ,"poweredBy"         :"Powered by <IMG src=\"/static/img/CapsicoHealth.small.png\">"
    ,"copyright"         :"Copyright &copy; %%CURRENT_YEAR%% All Rights Reserved."
    ,"overrideCssFile"   :"/static/css/overrides/asthma.css"
   }

 ,"eulas": [
     { "tenantName":"PepperT2", "eulaUrl":"/static/html/eula.capsico.html", "days":"60" }
   ]
   
 ,"beacon": {
      "emails":["ldh@capsicohealth.com"]
     ,"urgent":false
     ,"bits":[
          { "className": "wanda.beacons.AccessLogDailySummary" , "lookback":"10", "timing":"DAY" }
         ,{ "className": "wanda.beacons.AccessLogHourlySummary", "lookback":"24", "timing":"HOUR" }
         ,{ "className": "com.capsico.covid.beacons.CovidCommunityQuestionnaire", "lookback":"10" , "timing":"DAY" }
       ]
   }
   
 ,"twofishes-url": "http://localhost:8181/search"
 ,"tableauUrl":"https://demo-tab.capsicohealth.com"
 ,"tableauUser":"demo@capsicohealth.com"

 ,"extras":
    { "tableau-main": { "url" :"https://demo-tab.capsicohealth.com"
                     // "url" :"http://localhost:8000"
                       ,"user":"demo@capsicohealth.com"
                      }
     ,"twofishes": { "url":"http://localhost:8181/search"
                  // "url":"http://demo.capsicohealth.com:8181/search"
                   }  
     ,"looker-asthma": { "url"   :"https://capsicohealth.cloud.looker.com"
                        ,"embed" :"https://www.asthmapilotproject.com"
                        ,"secret":"1f2a2adb4c452e25e8cce3fdfcca24cc0131e930b7abccaf88b0120c88a2d410"
                        ,"models":"[\"asthmastaginglookerproject\"]"
                       }
    }
}
```