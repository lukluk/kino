```
env:
          - name: PATH
            value:  "/.well-known/assetlinks.json"
          - name: RESPONSE
            value: "[{\"relation\":[\"delegate_permission/common.handle_all_urls\"],\"target\":{\"namespace\":\"android_app\",\"package_name\":\"id.co.bebas.sales\",\"sha256_cert_fingerprints\":[\"AE:4A:5C:8B:74:FD:39:AE:1B:47:FD:BB:06:97:26:56:B9:07:27:24:83:78:EF:40:C6:B4:CF:20:9F:AC:A2:C9\"]}},{\"relation\":[\"delegate_permission/common.handle_all_urls\"],\"target\":{\"namespace\":\"android_app\",\"package_name\":\"id.co.bankmas.bebas.sales\",\"sha256_cert_fingerprints\":[\"AE:4A:5C:8B:74:FD:39:AE:1B:47:FD:BB:06:97:26:56:B9:07:27:24:83:78:EF:40:C6:B4:CF:20:9F:AC:A2:C9\"]}}]"
          - name: PATH2
            value: "/.well-known/apple-app-site-association"
          - name: RESPONSE2
            value: "{\"applinks\":{\"details\":[{\"appIDs\":[\"3PHJ2QPN2L.id.co.bankmas.bebas.sales\"],\"components\":[{\"/\":\"/activation\",\"comment\":\"Matches any URL with a path starts with /activation\"},{\"/\":\"/activation/*\",\"comment\":\"Matches any URL with a path starts with /activation/\"},{\"/\":\"/activation\",\"?\":{\"token\":\"*\"},\"comment\":\"Matches /activation path with any token query\"}]}]}}"
```

nodejs can read env like this may be untl 5 , PATH5, RESPONSE5, 
simple webserver basedon env input
include dockerfile 
include github action to build and push for amd and arm
