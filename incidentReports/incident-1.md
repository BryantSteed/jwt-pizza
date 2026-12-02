# Incident 2026-12-02 10-11-00

## Summary

On December 2nd 2026, around 10:11 AM Mountain Time, several of our users (about 2 users) experienced problems ordering JWT Pizzas from our website. The issue was caused by an outage in the cs329 pizza factory, which we believe happened at around 10:10am. We rely on the factory to mint pizzas.

The issue in the pizza factory caused it to fail to fulfill pizza orders at the factory, hence the "Failed to fulfill order at factory" message that our users saw. Instead, the factory returned 500 HTTP error codes to us, leaving us unable to fulfill any order. To our customers and franchisees that depended on us, we're sorry.

The issue persisted for about 10 minutes and was resolved by our team at 10:21 AM. We estimate that around 10-20 pizza orders failed during this time.

Our monitoring system detected a greatly increased number of errors in our logs and alerted our engineering team of the issue. The engineering team received the alert and began going through the logs to debug the issue.

This incident affected 100 percent of our 2 users. We have since submitted 2 support tickets, raised the issue on our social media page, and made calls to all 1 of our franchisees.

## Detection

The incident was detected when our "Errors Per Minute" alert went off and notified our on-call staff that errors per minute had exceeded 5. Bryant Steed from the engineering team was paged immediately through Discord.

![Bryant Discord Notification](discord-firing.png)

After two minutes, he sprung into action and began searching the logs. Luckily he wasn't asleep. Additional engineers will be placed on call so that he isn't the only point of failure.

## Impact

For 10 minutes between 10:11 AM and 10:21 AM Mountain Time, our users were unable to order pizza on 2026-12-02.

The incident affected 100 percent of our 2 customers that were active at the time, who experienced an inability to order JWT pizzas. 2 support tickets were raised by them and 2 social media posts.

## Timeline

10:10 AM - The pizza factory begins returning 500 responses and failing to fulfill orders
10:11 AM - The errors greater than 5 per minute threshold is reached and an alert is sent to our on-call engineer
10:13 AM - The engineer acknowledges the alert and begins digging through the logs
10:15 AM - The engineer discovered the end chaos link in the logs and went there, which fixed the issue.
10:21 AM - The issue formally stabilized and the alert sent a message to our engineer saying that the issue has been resolved.

## Response

After receiving a page, Bryant Steed, the on-call engineer, got to work on resolving the issue.

The page was received at 10:11 AM and the engineer started working on the issue at 10:13 AM. He logged into the Grafana system into the JWT Service dashboard and began looking through the logs.

## Root Cause

The cs329 pizza factory decided to play a prank on us by failing to fulfill our orders. Luckily, they gave us the ability to stop the prank by following a link that they sent us.

### Some light humor

We have already taken legal action against the cs329 pizza factory for our loss of revenue and damage to our customers and franchisees. We have plenty of evidence to suggest that their outage was deliberately targeted to us given the fact they sent us a URL to stop the outage. The full contents of our complaint can be found publicly as it has been filed in the 3rd US District Court.

## Resolution

The on-call engineer noticed that the log messages from the factory had a link annotated "follow link to end chaos." When the engineer followed the link, the factory sent back a message saying that the chaos was complete.

However, the link was partially masked because it contained a sensitive secret shared between us and the pizza factory. In order to retrieve the link in full, the engineer had to manually place a test order.

This confirmed his suspicion that the factory was playing a prank on our business, much to the detriment of our customers and franchisees.

The factory then began successfully minting pizzas and stopped returning 500 error messages. After a few minutes, by 10:21, the issue had completely subsided.

## Prevention

To prevent this from ever happening again, we have begun to implement a self-healing mechanism for these prank attacks from the cs329 pizza factory. Our new self-healing system will check the results from the pizza factory for an end chaos link. If present, the system will self-heal and submit a GET request to go there. Our engineers will ensure that the domain is the one for the pizza factory to prevent Cross Site Request Forgery attacks in case the cs329 pizza factory tries that.

As another mode of prevention, our team is working on implementing a mechanism to accept an order that cannot currently be fulfilled. The order would then be fulfilled as soon as possible and the JWT pizza would be accessible by the diner in the UI.

## Changes Made

We added an additional on-call engineer to better respond to failures of this nature.

We have also taken steps to begin implementing a self-healing mechanism to respond to these kinds of failures automatically.

## Action Items

1. Add an additional on-call engineer for Pizza Service
2. Implement a self-healing mechanism for the chaos link (careful with CSRF attacks)
3. Stop the factory from being a single point of failure by adding an option to accept orders asynchronously and process them later.