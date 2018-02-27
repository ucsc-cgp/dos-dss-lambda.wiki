Welcome to the dos-dss-lambda wiki!

Hi everyone!

### Check out the [Example Notebook](https://github.com/DataBiosphere/dos-dss-lambda/blob/master/example-usage.ipynb)!

I have a lambda running over the commons-dev DSS instance that will soon be loaded with the TOPMed data (by reference). If you're itching to try out the DOS methods against a standing service with cloud native URLs, I'm doing my best to keep this repository updated!

https://github.com/DataBiosphere/dos-dss-lambda

It includes links to the standing service, and you can see it in action in this example notebook or try it out in your browser by pasting "https://spbnq0bc10.execute-api.us-west-2.amazonaws.com/api/swagger.json" into swagger-ui.

And if you're the kind to copy and paste things from emails into terminals:

```
curl https://spbnq0bc10.execute-api.us-west-2.amazonaws.com/api/ga4gh/dos/v1/dataobjects/ed703a5d-4705-49a8-9429-5169d9225bbd
```

Or if you'd like to try our Python client:

```
from ga4gh.dos.client import Client
client = Client("https://spbnq0bc10.execute-api.us-west-2.amazonaws.com/api/ga4gh/dos/v1/")
c = client.client
models = client.models
c.GetDataObject(data_object_id="ed703a5d-4705-49a8-9429-5169d9225bbd").result()
```

There are a number of standing issues with the lambda that you can see in the repository. If you're having trouble getting off the ground, please post an issue! Also check out the [Example Notebook](https://github.com/DataBiosphere/dos-dss-lambda/blob/master/example-usage.ipynb)!

We're still working on getting the DSS to properly load the TOPMed data by reference, so stay tuned for that! As Moran mentioned, I've set up a similar service for indexd in our Data Biosphere:

https://github.com/DataBiosphere/dos-indexd-lambda

It exposes some interesting features regarding access control that recently changed and needs to be updated to the latest DOS release, but I'm working to keep feature parity there as well! Although there are a few other players working with DOS, my focus is on presenting services that folks in this group can begin to develop against, so let me know your issues! There is an open issue to implement a Java client for the DOS schemas, which I imagine y'all will need!

If you'd like to understand DOS better apart from the DSS and lambdas, there's a toy server in the Data Object Service schemas repository. Jeff Gentry has given some input there but we'd love more! We are hoping that the schema for "aliases" in DOS will be enough to support the various identifier schemes we may see from KC2.