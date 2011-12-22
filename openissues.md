For version 1.1
----------------
Add compile-time assert commonincludes.h if BOOST_ASSERT is not defined.  (Evidently there are older versions of Boost that don't define BOOST_ASSERT?)

Either ship xxd source code or convert the resource compile step to be a perl script.  (Who does't have perl installed?)

If the client request is detected by the server as "legacy rfc 3489" (i.e. magic cookie is not present), we send back the legacy CHANGED-ADDRESS (0x0005) attribute instead of OTHER-ADDRESS (0x802c).  But why do we not do the equivalent for SOURCE-ADDRESS (0x0004) and RESPONSE-ORIGIN (0x802b)?  Consider adding this for better legacy interop.

Seems like a similar handling could be done for legacy "response-address" and the newer "response-port". We could attempt to honor "response-address", by mapping it to an equivalent "response-port" (but ignore the IP address part of the request)
