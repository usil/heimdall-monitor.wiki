```
if(pathName === "/default/callback"){
        window.history.pushState('', '', '/');
        var heimdallUserToken = params.access_token;
        if(typeof heimdallUserToken === 'undefined'  || heimdallUserToken == null ){
          console.debug("token was not received in /default/callback, go to login");
          document.dispatchEvent(new CustomEvent("simple-event", {
            'detail': {
              eventId: "unauthorizedEventHandler"
            }
          }));
          resolve();
          return;
        }

        var tokenInformation = await this.heimdallApiClient.tokenValidate(heimdallUserToken)
        if (tokenInformation.code === 200000 && tokenInformation.content.active === true) {
          console.debug("token was received in /default/callback and it is active, go to home");
          localStorage.setItem("heimdallUserToken", heimdallUserToken);
          //heimdallUserToken exists and is valid
          document.dispatchEvent(new CustomEvent("simple-event", {
            'detail': {
              eventId: "homeDashboardHandler"
            }
          }));
          resolve();
        } else {
          //go to login page
          console.debug("token was received in /default/callback but is not active, go to login");
          if (heimdallUserToken == null) {
            document.dispatchEvent(new CustomEvent("simple-event", {
              'detail': {
                eventId: "unauthorizedEventHandler"
              }
            }));
            resolve();
            return;
          }
        } 
      }
```