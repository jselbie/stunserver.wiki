For version 1.1
----------------
Add compile-time assert commonincludes.h if BOOST_ASSERT is not defined.  (Evidently there are older versions of Boost that don't define BOOST_ASSERT?)

Either ship xxd source code or convert the resource compile step to be a perl script.  (Who does't have perl installed?)

If the client request is detected by the server as "legacy rfc 3489" (i.e. magic cookie is not present), we send back the legacy CHANGED-ADDRESS (0x0005) attribute instead of OTHER-ADDRESS (0x802c).  But why do we not do the equivalent for SOURCE-ADDRESS (0x0004) and RESPONSE-ORIGIN (0x802b)?  Consider adding this for better legacy interop.

Seems like a similar handling could be done for legacy "response-address" and the newer "response-port". We could attempt to honor "response-address", by mapping it to an equivalent "response-port" (but ignore the IP address part of the request)

Got a very ambiguous report from a user that he couldn't get his "sip device" (frizbox) to "log in and register" with the stunserver code base.  But when he switched to Vovida, it works. I am deeply confused because he has been very limited in providing details. I suspect he's confusing "sip server" and "stun server". But that doesn't explain why he thinks it works with Vovida's code base. This would be a good opportunity to review how closely our responses mirror Vovida for legacy requests.  It would not surprise me if there is stun client code in the wild that expects attributes in a certain order and/or is hardcoded to expect a response formatted in a certain way.  Or perhaps there is an auth issue?  Consider contacting fritzbox after the holidays.

Now that ITransport thing has been removed, does it make sense for CStunServer to be a refcounted object with a mandatory factory?  (Perhaps so...)

