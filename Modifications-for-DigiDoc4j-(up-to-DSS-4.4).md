# Custom commits to the repository
Here are the changes that were made to the DSS library before the 4.6RC1 merge happened and all the changes were reviewed and added manually back to the new version.
## Summary
- [Functionality that is necessary in DSS](#functionality-that-is-necessary-in-dss)
- [Should investigate if needed in DSS](#should-investigate-if-needed-in-dss)
- [Can be done directly in DigiDoc4j](#can-be-done-directly-in-digidoc4j)
- [Can be discarded](#can-be-discarded)

## Functionality that is necessary in DSS
Here is the list of functionality that is necessary for DigiDoc4j.

### Storing manifest, bdoc support
- https://github.com/esig/dss/commit/4f8f9ed7a1786aba93fe4e1996dd88ccd55d5670
- https://github.com/esig/dss/commit/0b004d51562d49aeba74497d155b60f22213dc6d
- https://github.com/esig/dss/commit/f5d9ff224812a95b813bc3b33728b22e6a41fc05
- (https://github.com/open-eid/sd-dss/commit/6397a2faadf1550eb0b3b1057c8235117081ec62)
- (https://github.com/open-eid/sd-dss/commit/09a870207818d132402a09805b3cdf6703b73819)
- Storing manifest (ASiCService), removed in the future commits
+ implements getSignatures() and removeSignature() methods is not needed (ASiCContainerValidator), exists in the remote repository

### Responder cert id attribute for responder certificates
79253142 adds responder cert id as attribute for xades:EncapsulatedX509Certificate if it is responder cert
- https://github.com/open-eid/sd-dss/commit/0cd64d574566f9509a3491fea1c6321718837b9c
- https://github.com/open-eid/sd-dss/commit/3227501415b0fe81011b3a692d867d2c6b6d96a2
- Needed by jDigidoc
Was later reintroduced by this commit
 - https://github.com/open-eid/sd-dss/commit/581054a82a7fa8d36d9a7d158b273ec5b6a2e254

### Validate OCSP response time with timestamp time
83468454 Check delta time ocsp producedat and timestamp time
- https://github.com/open-eid/sd-dss/commit/f37387ba58920c62f04d96bc7c3c5452ce123835
- https://github.com/open-eid/sd-dss/commit/a1b3d5225d1d5b1a2c7f8bb1ea17af28c80ad1c8
- https://www.pivotaltracker.com/story/show/83468454
- That's a necessary functionality for Estonian BDoc
- Perhaps could be added to DSS as a pull request

### BDOC-TM functionality
- 74204488 BDOC-TM creation
- 80273042 fixes signature validation flow when nonce is not valid asn1 object
- 80273042 cheks policy OID when policy is provided
- 80273042 BDOC-TM validation with nonce
- 80272862 error message for invalid nonce more readable
- 84757124 fixes merge bug
- https://github.com/open-eid/sd-dss/commit/32aa3f4950a6d677d85e1ac78bb5e06296184a72
- https://github.com/open-eid/sd-dss/commit/03c93cca97e131709a9e12e805fa0c9b44b567e9
- https://github.com/open-eid/sd-dss/commit/0647a8b774bde178ff8dae5e8353c39df1105faa
- https://github.com/open-eid/sd-dss/commit/671fa18b8e0059d2dac8f259788bbe52f6e51c44
- https://github.com/open-eid/sd-dss/commit/84f6891ae3fdee721a2620d6be4656f53c6d28c3
- https://github.com/open-eid/sd-dss/commit/89a5eb54aa51bc8e3ad1248252374e92818f3616
- https://github.com/open-eid/sd-dss/commit/a66227d28968a74321913ac6c66d9993b7081669
- https://www.pivotaltracker.com/story/show/74204488
- https://www.pivotaltracker.com/story/show/80273042
- https://www.pivotaltracker.com/story/show/80272862
- Necessary functionality for BDOC-TM

### manifest.xml must be before signatures.xml
84756006 manifest.xml must be before signatures.xml
- https://github.com/open-eid/sd-dss/commit/89f4269b8134a7cabcdb58ba20cc940a008f2e86
- https://www.pivotaltracker.com/story/show/84756006
- Necessary for jDigidoc functionality

### Exceptions from thread pool are propagated to the callers of validate()
- https://github.com/open-eid/sd-dss/commit/7d9b9e613a98fa1d8041b9be3e6ca83c1d556985
- Should be included
- A lot of refactoring has been done and things have been fixed with the last merge

### Throwing SigningCertificateExpiredException istead of DSSException
SKISO-207107 - SKIS-1396: Reformat code.
- https://github.com/open-eid/sd-dss/commit/d19deb95b70a31f0dfdd01fdab567c5780dc5abe
- Throws a nicer exception


## Should investigate if needed in DSS

Here is a list of commits that must be investigated if these changes are still necessary or have been fixed or become obsolete.

### Fixed signature removal
- https://github.com/open-eid/sd-dss/commit/ea60279ca09836a78fee26a31f2f50d422b67805
- https://github.com/open-eid/sd-dss/commit/fd65bf4a0318554148974cf47eae7d0e8e0bc892
- Changes to ASiCContainerValidator.removeSignature method
- Unknown why this commit was not added to the remote repository

### Using signature file name
if signature file name is set then uses it also in case of first signing instead of name signature001.xml
- https://github.com/open-eid/sd-dss/commit/1f29939d8ef34289d472c5682325d6294071614b
- Slight differences
- SignatureFileName is also taken in the remote repo

### Utility to report when test signature is found
- https://github.com/open-eid/sd-dss/commit/847dc83427b0b586eef612402d9799225009ad1f
- Formatting has been changed, impossible to understand what has changed
- https://www.pivotaltracker.com/story/show/79575976

### It is possible to extend document with more than one signature (earlier was possible to extend only one signature)
- https://github.com/open-eid/sd-dss/commit/d6f6738fc4ab4f3fa17eda3bfd591854d39b02a6
- https://www.pivotaltracker.com/story/show/78173568
- Could be fixed in 4.6

### Disabled signature reference verification.
- https://github.com/open-eid/sd-dss/commit/7f976a4fea938701bddc80eeea2eac62f39a4173
- By DDS team
- Not sure if necessary

### Adding zip containers as data files
82109122 adds fix for adding docx (or other zip container type files)
- https://github.com/open-eid/sd-dss/commit/f573d23881480f1e7a89f25dd231197912832723
- https://www.pivotaltracker.com/story/show/82109122
- Impossible to include this commit, too much refactoring has been done
- Probably is already solved and can be discarded


### Fixes to handling mime type, policy, signer roles and location
- 84569704 handles mime type correctly
- 84573404 handles signer roles, policy and signing location correctly
- https://github.com/open-eid/sd-dss/commit/e9c8c520a60282a07dd464ae8e8eb0a5e6f198a0
- https://github.com/open-eid/sd-dss/commit/8d2947e6ec8702d268110785026b25e4a14af0dc
- https://www.pivotaltracker.com/story/show/84573404

### Fixes timestamp signature validation
84684590 error for file with broken timestamp
- https://github.com/open-eid/sd-dss/commit/8095652a28b5c9144456cc63a32303269247249b
- https://github.com/open-eid/sd-dss/commit/91197d9b3a768fede2addac28aba560690e9f32e
- https://www.pivotaltracker.com/story/show/84684590
- Validates timestamp signature
- Should check if it's already implemented in DSS or not
- If this is a bug in DSS, then reportit and fix it with a pull request

### Adding DigiDoc4j version as container zip comment
74203294 Adding the library’s version information to the container (zip comment)
- https://github.com/open-eid/sd-dss/commit/241ee5ae15188ebc8f8c995e624af394d9f03fc9
- https://www.pivotaltracker.com/story/show/74203294
- Why is this necessary in the first place?
- Better store it in the manifest.xml file or somewhere BDOC specific. Zip comment is used by DSS for other asic containers

### Validating OCSP revocation
80272904 OCSP revoked message now used
- https://github.com/open-eid/sd-dss/commit/2c160f2187a144bcffbcf8b10eefd7b3d687ce16
- https://www.pivotaltracker.com/story/show/80272904
- Should check if it's already in DSS
- If this is a bug in DSS, then reportit and fix it with a pull request

### Specific exception for certificates with unknown status
Will now throw specific exception if certificate is in status Unknown.
- https://github.com/open-eid/sd-dss/commit/b1c5e07982676b3362301ad26e49d601c8af4cfa
- Should be included
- Should be investigated if this functionality could be fixed with contstraint xml file

### State and postal code ordering
DDS-207480 DDS-1631 StateOfProvince, PostalCode correct order
- https://github.com/open-eid/sd-dss/commit/b0faf686ba1edfc3e4262aeec35f15316862b073
- Should investigate if it's really necessary
- State and postal code ordering should not be important

### TSL signature validation
98727714 validate TSL signature
- https://github.com/open-eid/sd-dss/commit/e6a42ee27d4d8c2775b6fbc39d63668828daef23
- https://github.com/open-eid/sd-dss/commit/702aba7cd98155202debaeb16c1cc1b4f0cc1f1a
- https://www.pivotaltracker.com/story/show/98727714
- https://www.pivotaltracker.com/story/show/108066580
- Most of it should be in 4.6RC1 already
- Should investigate is there anything additional to be added

### OCSP request failed exception
108065658 fixed throwing OCSP request failed exception
- https://github.com/open-eid/sd-dss/commit/ca8c3a4d08b22d85ab0ef6097537dd1a55dbaca4
- If OCSP request fails, then signing should throw an exception
- That's already included in another commit
- Should investigate if DSS supports that functionality

### Trimming mimetype
- Some test files have mimetype (application/vnd.etsi.asic-e+zip) with a line break. This is invalid container format
- ASiCContainerValidator.getMimeType would call trim on reading the mimetype to remove any line breaks and whitespace
- Not necessary as mimetype with linebreaks are invalid containers anyway


## Can be done directly in DigiDoc4j
Here are features that could be done on DigiDoc4j side without changing DSS.

### user-agent information in http header
74203436 adds user-agent information to http header
- https://www.pivotaltracker.com/story/show/82115222
- https://www.pivotaltracker.com/story/show/74203436
- This can be solved by using custom DataLoader within DigiDoc4j, no need to add it to DSS
- Current functionality has been refactored too much to add this commit

### user-agent data in timestamp query
82115222 adding user-agent data to timestamp query
- https://github.com/open-eid/sd-dss/commit/03295998d005187958743876deabc76c98f2360c
- https://www.pivotaltracker.com/story/show/82115222
- Same as above, should not be necessary

### HTTPClient set to transient
- https://github.com/open-eid/sd-dss/commit/fb3d27454f3304036c99a45eb10705fb9fc2fc22
- Not needed anymore if DataLoader is introduced in DigiDoc4j

### TSL loading timeout
84912908 Possibility to set TSL loading timeout
- https://github.com/open-eid/sd-dss/commit/67069aa1910aa500f37e456abbaa3accee2d7c26
- https://github.com/open-eid/sd-dss/commit/0c1d35c1862759b7cf8274dbe52749cf8aa272e9
- https://www.pivotaltracker.com/story/show/86516662
- This is in DataLoader that can be done on DigiDoc4j side

### Fixed encoding of URIs in XAdES signatures
- https://github.com/open-eid/sd-dss/commit/3967a074f245cff2b008898950e49fe349f3edd0
- Should be investigated if this can be done in DigiDoc4j
- Functionality has moved from SignatureBuilder to XAdESSignatureBuilder

### Revocation strategy fix
DDS-207482 - DDS-1633 - Revocation strategy fix.
- https://github.com/open-eid/sd-dss/commit/57fd12321c7c4039ce384c56b423aba7d81658cd
- https://github.com/open-eid/sd-dss/commit/60bab32f06932e0f8d738f3af7399e800e9e1a54
- Perhaps it could be configured with constraint.xml


## Can be discarded
Here are commits that can be discared, because those changes have been introduced to the original library or are obsolete or just noise.

### Added XMLDocumentValidator.getSignature
Merge branch 'develop' of ssh://stash.ria.ee:7799/baas/sd-dss into develop
- https://github.com/open-eid/sd-dss/commit/85b25aa906a7c4d7f7dc041e49dea188f74b1117
- Added XMLDocumentValidator.getSignature method
- This method has been removed and not being used by anyone
- Can be discarded

### Merge commits
Merge from upstream
- https://github.com/open-eid/sd-dss/commit/48678481a13623b2e27900c9176692f9fe897eb4
- https://github.com/open-eid/sd-dss/commit/3010e812851f80cc8ed0fe16bb555150b62d8308
- https://github.com/open-eid/sd-dss/commit/fba47f6d7ef8edab45c5fe146beeca00d6c8cdd0
- https://github.com/open-eid/sd-dss/commit/fcef37a251e7f435973707f4756f083c9eb140bf
- https://github.com/open-eid/sd-dss/commit/c5015fe72c6ce589fc8dcdc5855d9a15dd37be61
- https://github.com/open-eid/sd-dss/commit/0e24a1d52abe0f6e139272318b77a863ca3933c3
- https://github.com/open-eid/sd-dss/commit/390fdd73e9e1bcfc05cdaa7f75531384797b2414
- https://github.com/open-eid/sd-dss/commit/588a62e87c7917f0608648cc58c0da28526416b1
- https://github.com/open-eid/sd-dss/commit/204bb6a6980877daff8af9cee8c55fd760ca4c30
- https://github.com/open-eid/sd-dss/commit/c35a947f6435fff392928d74e7706e23bca13c4f
- https://github.com/open-eid/sd-dss/commit/46c2ea581355975d5118818033d1596c97c57dac
- https://github.com/open-eid/sd-dss/commit/62dbaa302306869050186835423e207dfe97878b
- https://github.com/open-eid/sd-dss/commit/215b25688fa1fbe7ecb52bf07d446f54c48ce25d
- https://github.com/open-eid/sd-dss/commit/a8ab641f2cdb124808cf19f22f8721b4ec9595fb
- Difficult to understand if any custom changes have been added

### Serializable interfaces
80726988 adds implements Serializable
- https://github.com/open-eid/sd-dss/commit/65d4a9893faac7cc122cdcc90afdde5d90cf2485
- https://github.com/open-eid/sd-dss/commit/407628419232863fbb6da9c6fc2a70ab806d78d2
- https://github.com/open-eid/sd-dss/commit/113cb6aa9d06c6c15aeee4458d6303ca1f8a5f41
- https://github.com/open-eid/sd-dss/commit/d00759379b761af53583d9498b175a979451fbf8
- https://github.com/open-eid/sd-dss/commit/3438d12e300ff2c28414ffd166bda66f634bcfe7
- https://github.com/open-eid/sd-dss/commit/4850270a3515efa1d680c152b71dd40128489215
- https://www.pivotaltracker.com/story/show/80726988
- Functionality for serializing container
- Most classes are already serialized
- Missing ones are CertificateVerifier, ProcessParameters (SigningCertificateValidity?)

### Merge commits
Merge remote-tracking branch 'upstream/develop' into bdoc
- https://github.com/open-eid/sd-dss/commit/4e8edcdf3d23f7dbb7fe791cd39b0b76739b188b
- https://github.com/open-eid/sd-dss/commit/b7689570df21456cf1319373734171754aaa476a
- https://github.com/open-eid/sd-dss/commit/3519c1598e22108ec70329c61f6714f50021d0ed
- https://github.com/open-eid/sd-dss/commit/db05ca40fe0b02d738a393117dae388c2d518777
- Looks like a merge commit
- Can be discarded

### Merge commits
Merge branch 'bdoc' of ssh://stash.ria.ee:7799/baas/sd-dss into bdoc
- https://github.com/open-eid/sd-dss/commit/c2d3d897719521cac08c3f8e9699035bdeda424d
- https://github.com/open-eid/sd-dss/commit/858ec6e9e105f4859bafaefa76ed6ee143c805c4
- Looks like a merge commit
- Can be discarded

### URL encoder for reference URIs
81671226 handles URL encoder reference URI values
- https://github.com/open-eid/sd-dss/commit/9b2c855ad9f379a6893cecbc42d5e6c880c50f82
- https://github.com/open-eid/sd-dss/commit/f738fe6f8975f64293e516026792f9ecc1cdb75f
- https://www.pivotaltracker.com/story/show/81671226
- Looks like this has been fixed already, no need to include this commit

### Nullpointer fix
prevent NPE
- https://github.com/open-eid/sd-dss/commit/ea6fa7c099655cb1af795f3a724b69de4f38411a
- Old NPE fix
- not needed anymore

### Merge commit
Merge remote-tracking branch 'open-eid/bdoc' into sk-dds
- https://github.com/open-eid/sd-dss/commit/da8b212cb939f9bb6dbdd0ac67406003d2e8efaf
- Nortal pull request
- Impossible to understand what has changed
- Very large merge commit

### Merge commit with a twist
Merge remote-tracking branch 'upstream/develop' into bdoc
- https://github.com/open-eid/sd-dss/commit/559e6a08b8029d5c499d6e84d0c3fd69a22832da
- Dont know what it does and it's not possible to add it to the 4.6 release as too much has been refactored

### Fixed compilation errors after merge
- https://github.com/open-eid/sd-dss/commit/2fabc9c47b61872ba651dd3e54496c664eaf9bae
- This class doesnt exist anymore, can be discarded

### When signing raw and cert is revoked an exception should be thrown.
- https://github.com/open-eid/sd-dss/commit/493a872a9a34cebf203e7e0517cc2a5f84cc9315
- This is not included anymore and is not necessary and an exception should not be thrown at that point

### DDS hack
Temporarly added a hack for the ability to trust certificates based on the public key hash
- https://github.com/open-eid/sd-dss/commit/ed7ff0a65a1566309ffe30a1202061bf76f0d1b8
- https://github.com/open-eid/sd-dss/commit/6a2328ba8a947fa5c657645d91d927d791df0ff1
- This is not included anymore (DDS specifics), rolled back
- Can be discarded

### Merge commit
Merge branch 'publish' of https://github.com/nortal/sd-dss into nortal-publish
- https://github.com/open-eid/sd-dss/commit/b78cd19b4f9aeca06e139f51b5ddf306fef4f8a1
- https://github.com/open-eid/sd-dss/commit/52b72fdc94f8a4d818b989f87bba8449dad9af33
- https://github.com/open-eid/sd-dss/commit/1a2e6176bdb1157fc70ebe2978d824eff9ffda7e
- Merge commit, not necessary, but helpful to see what was included with DDS pull request

### Remove noValidTimestamp exception
remove noValidTimestamp exception, changed version
- https://github.com/open-eid/sd-dss/commit/d13e007c6d1ac0af4dbf8922e58323945ba25795
- Already included in 4.6RC1

### Fixed unit tests after large DSS refactoring
- https://github.com/open-eid/sd-dss/commit/9790ade50f1a9931868e1a0370b7c49b212b73bf
- No new functionality added, but can be helpful for adding future functionality

### Version and logging change
Changed version to 4.4.RC2.d4j.2 and reduced logging to info level.
- https://github.com/open-eid/sd-dss/commit/05139ecab1f047075436cd7094f9d6f5c3ded13c
- Not important, convinience change to reduce logging