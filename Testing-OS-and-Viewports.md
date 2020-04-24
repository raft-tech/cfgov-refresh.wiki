THIS NEEDS TO BE EDITED AND FORMATTED:  I copied it from mattermost

First of all, CFPB has a procedure that's listed in one of the docs in Hubcap in their enterprise GitHub about requesting an exception to their browser support rules. You'll want to do that, because otherwise they will expect you to support all the way down to IE 8 or something nuts like that. 

For this app, I'd suggest support targets that look something like this - last 3 versions of Chrome, last 3 of Safari (mobile and desktop), last 3 of Firefox (mobile and desktop), last 3 of MS Edge, and maybe IE 11 if they insist

As far as OS and viewport sizes, that's really going to depend on CFPB's Google Analytics and what those report as the most common resolutions
In general, iOS and Android, testing in Mobile Safari, Chrome, and Firefox.


Make sure it looks okay at viewport widths as small as 320px
and just make sure it scales fluidly up to like 1200px
since we're not really doing anything specific for desktop besides making it not look all stretched out

This app will have issues running in IE 11, IIRC, because the version of MobX I'm using requires the ES6 Proxy API and IE doesn't have it. So if IE 11 is a requirement, you may need to downgrade MobX to v4

The API is largely the same, but the way you work with arrays is slightly different
You may also be able to avoid downgrading if you can find a good Proxy polyfill library
but that's all contingent on needing IE 11 support to begin with. I'd argue strongly against needing that
since it's a mobile first app aimed at people using it on their phones