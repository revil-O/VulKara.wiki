# Content rules

The model licences forbid, among other things, sexual content involving minors and intimate pictures of real people
without their consent. VulKara enforces this:

1. **Prompt check**: a prompt that combines sexual terms with terms for minors (English and German, including ages
   below 18) is refused before anything is computed.
2. **Consent question**: a sexual prompt combined with an input picture asks whether the people shown have
   consented: **Yes, continue** sends the job, **No, cancel** drops it.
3. **Result check**: every result is checked before it is shown, and the check fails closed: a result that cannot
   be checked is not shown. Nudity together with a likely minor is always blocked. While *Allow nudity* is off, any
   nudity is blocked. A blocked result is deleted, and the job says why. For videos, frames are sampled.
4. **AI marking**: pictures carry XMP metadata (`trainedAlgorithmicMedia`, creator tool *VulKara*, model), and
   videos carry a comment.

The filter models (about 330 MB each) are downloaded the first time they are needed.
