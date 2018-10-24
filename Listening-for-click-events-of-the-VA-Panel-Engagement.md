
```js
    if (lpTag && lpTag.events && lpTag.events.bind) {
      lpTag.events.bind('LP_OFFERS', 'OFFER_CLICK', (eventData, eventName) => {
        var _regexCheckEngagementName = new RegExp(':vap:','g');
        if (eventData.engagementType == 5 && _regexCheckEngagementName.test(eventData.engagementName) )
        {
          console.log('OFFER_CLICK => you clicked on the VA Panel start chat button! => ', eventData);
        }
        
      });
    }

```

