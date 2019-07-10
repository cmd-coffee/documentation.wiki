### 2019-07-10
Looks like Zoom responded to the backlash. Kinda. I have a few zoom accounts and I've received no message from them letting me know the importance of updating to the latest - or better still, telling me if I have ever removed the app, I need to click on a link which will launch it so they can click the "uninstall" option... It turns out people care about security. Its a sad place to be where user preferences would take precedence over security issues. Could you imagine a doctor with similar policies? Oh right, bad metaphor. They have a code of ethics, a license that can be suspended, the ability to be sued for malpractice or even get arrested. Zoom just has to write a blog post that sounds like they have taken care of the issue and sweep their lack of response under the rug of user experience. grumble, grumble... someone give me a bone.

Some changes were pushed to production today, including promoCode for posting an order. CLI updates to follow.

### 2019-07-09

Holy Zoom, WTF??? [This guy is awesome.](https://medium.com/bugbountywriteup/zoom-zero-day-4-million-webcams-maybe-an-rce-just-get-them-to-visit-your-website-ac75c83f4ef5) He should get some kind of commendation. Its a little concerning that crap like this happens and the accountability trail is, well, is anything? We could be doing better. A lot better. I believe the chances people in Zoom were unaware this issue existed before Jonathan pointed it out are minuscule. I think the chances it hasn't been exploited are equally small. 

On the cmd.coffee side of things, we did some cleanup. Stuff you may not see on your end of things, but I think are going to give you a better experience. We're adding some promotions to the system. That will be in place before next week. We still are invite only, and the promotions are also only going to be shared privately for now. If you are already a customer, ping us at support@cmd.coffee and ask for a promo code. We need to test our discounts out!

### 2019-07-02

Wow, its July and more than a week since we updated this log. I guess we've been busy! Some changes to the API -- we are now version "0.2" and version information is included in the header response of all calls, so you can tell what version you're dealing with. We'll keep improving this as time goes on... or we'll just switch over to GraphQL and forget about versioning. At least that's what the guy who gave a talk at QCon last week said they were able to do... 

In other news, we now validate addresses when you place an order. Its possible an address will be shippable but fail the validation so it would be nice to have a flag in the order request to avoid shipping validation. In the meantime if you can't ship coffee to your address, send us a message at support@cmd.coffee and we'll figure something out.



### 2019-06-23 

The crystal app is up! I am excited! Evan had a lot of good feedback on the API and I've already started making the changes. I'll be at qcon this week. I'm looking forward to seeing what people think about cmd.coffee. I'm also looking forward to learning a thing or two that will help us improve our services.

