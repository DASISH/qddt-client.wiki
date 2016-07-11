CodeDomain |||| QDDT priority 1 | QDDT priority 2 | Comment
--- | --- | --- | --- | --- | --- | ---
d:CodeDomain | | ||v||Inline in DDI as CodeDomain references a maintainable structure (codelist).
 |r:RecommendedDataType|||?||Is this needed in the context of PAPI/CAPI questionnaires?
 |r:GenericOutputFormat|||v||
 |r:CodeListReference|||v||
 ||r:URN|xs:string|||
 ||r:Agency|xs:string maxLength: 253 minLength: 1|||
 ||r:ID|xs:string|||
 ||r:Version|xs:string|||
 ||r:UserID|xs:string|||
 ||r:TypeOfObject|xs:string|||
 |r:CodeSubsetInformation|||||
 ||r:IncludedLevel||||
 ||r:IncludedCode||||
 |r:label|||v||
 |r:Description|||?||Do we need this?
 |r:ContentDateOffset||||?|Do we need this?
 |r:ResponseCardinality|||v||

CategoryDomain |||| QDDT priority 1 | QDDT priority 2 | Comment
--- | --- | --- | --- | --- | --- | ---
d:CategoryDomain | | ||v||Inline in DDI as CategoryDomain references a maintainable structure (CategoryScheme).
 |r:RecommendedDataType|||?||Is this needed in the context of PAPI/CAPI questionnaires?
 |r:GenericOutputFormat|||v||
 |r:CategorySchemeReference|||v||
 |r:ContentDateOffset||||?|Do we need this?
 |r:Description|||?||Do we need this?
 |r:label|||v||
 |r:ResponseCardinality|||v||

DateTimeDomain |||| QDDT priority 1 | QDDT priority 2 | Comment
--- | --- | --- | --- | --- | --- | ---
d:DateTimeDomainReference | | ||||ResponseDomainReference TypeofObject should be set to ManagedDateTimeRepresentation
 |r:URN||xs:string|v||
 |r:Agency||xs:string maxLength: 253 minLength: 1|v||
 |r:ID||xs:string|v||
 |r:Version||xs:string|v||
 |r:TypeOfObject||enumeration of xs:string|v||Required in DDI. Object set to ManagedDatetimeRepresentation
 |r:label|||v||
 |r:Description|||?||Do we need this?
 |r:ResponseCardinality|||v||
 |r:ContentDateOffset||||?|Do we need this?
r:ManagedDateTimeRepresentation | | ||||
 |r:URN||xs:string|v||
 |r:Agency||xs:string maxLength: 253 minLength: 1|v||
 |r:ID||xs:string|v||
 |r:Version||xs:string|v||
 |r:UserId||xs:string||v|
 |r:UserAttributePair|||v||Controlled vocabulary for publication status
 ||r:AttributeKey|xs:string||||
 ||r:AttributeValue|xs:string||||
 |r:BasedOnObject|||v||
 ||r:BasedOnReference|||||
 ||r:BasedOnRationaleDescription|string+||||
 ||r:BasedOnRationaleCode|xs:string||||
 |ManagedDateTimeRepresentationName|string+|xs:string|v|||
 |r:label|||v||
 |r:Description|||v||
 |r:RecommendedDataType|||?||s this needed in the context of PAPI/CAPI questionnaires?
 |r:GenericOutputFormat|||v||
 |r:DateFieldFormat||||v|
 |r:DateTypeCode|||v||

NumericDomain |||| QDDT priority 1 | QDDT priority 2 | Comment
--- | --- | --- | --- | --- | --- | ---
d: NumericDomain Reference | | ||v||ResponseDomainReference (see DateTimeDomainReference above). Type of object should be set to MangagedNumericRepresentation
r:ManagedNumericRepresentation||||v||
 |r:URN||xs:string|v||
 |r:Agency||xs:string maxLength: 253 minLength: 1|v||
 |r:ID||xs:string|v||
 |r:Version||xs:string|v||
 |r:UserId||xs:string||v||
 |r:UserAttributePair|||v||Controlled vocabulary for publication status
 ||r:AttributeKey|xs:string||||
 ||r:AttributeValue|xs:string||||
 |r:VersionResponsibilityReference||||v|
 |r:VersionRationale|||v||
 ||r:RationaleDescription|string+||||
 ||r:RationaleCode|xs:string||||
 |r:BasedOnObject|||v||
 ||r:BasedOnReference|||||
 ||r:BasedOnRationaleDescription|string+||||
 ||r:BasedOnRationaleCode|xs:string||||
 |r:ManagedNumericRepresentationName|String+|xs:string|v|||
 |r:label|||v||
 |r:Description|||v||
 |r:RecommendedDataType|||?||s this needed in the context of PAPI/CAPI questionnaires?
 |r:GenericOutputFormat|||v||
 |r:NumberRange|||v||
 ||r:High|xs:decimal||||
 ||r:Low|xs:decimal||||
 |r:NumericTypeCode|xs:string||v||Controlled vocabulary recommended

ScaleDomain|||| QDDT priority 1 | QDDT priority 2 | Comment
--- | --- | --- | --- | --- | --- | ---
d:ScaleDomainReference||||v||ResponseDomainReference (see DateTimeDomainReference above). Type of object should be set to MangagedScaleRepresentation
r:ManagedScaleRepresentation||||||
 |r:URN||xs:string|v||
 |r:Agency||xs:string maxLength: 253 minLength: 1|v||
 |r:ID||xs:string|v||
 |r:Version||xs:string|v||
 |r:UserId||xs:string|v||
 |r:UserAttributePair|||v||Controlled vocabulary for publication status
 ||r:AttributeKey|xs:string||||
 ||r:AttributeValue|xs:string||||
 |r:VersionResponsibilityReference||||v|
 |r:VersionRationale|||v||
 ||r:RationaleDescription|string+||||
 ||r:RationaleCode|xs:string||||
 |r:BasedOnObject|||v||
 ||r:BasedOnReference|||||
 ||r:BasedOnRationaleDescription|string+||||
 ||r:BasedOnRationaleCode|xs:string||||
 |r:ManagedScaleRepresentationName|string+|xs:string|v|||
 |r:label|||v||
 |r:Description|||v||
 |r:RecommendedDataType|||?||s this needed in the context of PAPI/CAPI questionnaires?
 |r:GenericOutputFormat|||v||
 |r:ScaleDimension|||v||
 ||r:NumberRange||v||
 |||r:High||||
 |||r:Low||||
 ||r:Anchor||v||
 |||r:CategoryReference||||
 ||r:Label||v||
 ||r:MarkedIncrement||v||
 ||r:ValueIncrement||v||
 |r:DimensionIntersect||||?|Relevant if scales have more than one dimension. Do we need this?
 ||r:IncludedDimension||||
 |r:DisplayLayout|xs:string|||v|Controlled vocabulary