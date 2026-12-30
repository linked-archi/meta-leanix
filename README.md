# Linked.Archi LeanIX Meta Model Ontology

RDF/OWL representations of the SAP LeanIX Meta Model fact sheet types and their relationships,
extending the [Linked.Archi core ontology](https://meta.linked.archi/core). [`module.json`](module.json) lists the RDF sources, canonical namespaces and icon mount.

## Versioning Strategy

Unlike the ArchiMate ontology (which uses the unversioned `archimate/onto#` for the current
version with `owl:versionIRI` for specific versions), the LeanIX ontology uses separate
namespaces for v3 and v4 because the meta model underwent structural changes that alter
the semantics of shared class names:

- `:Application` in v4 has subtypes (BusinessApplication, AIAgent, Microservice, Extension) that
  don't exist in v3
- `:Process` moved from a top-level fact sheet type in v3 to a subclass of `:BusinessContext`
  in v4
- `:UserGroup` (v3) was replaced by `:Organization` (v4) with different semantics
- `:Project` (v3) was replaced by `:Initiative` (v4) with broader scope

Loading both versions into the same triplestore with the same namespace would produce
contradictory class hierarchies. Therefore:

| Version | Namespace | Prefix | Status |
|---|---|---|---|
| v4 | `https://meta.linked.archi/leanix/onto#` | `lmm:` | **Current** |
| v3 | `https://meta.linked.archi/leanix/v3/onto#` | `lmm3:` | Deprecated |

The v3 ontology is marked `owl:deprecated true` with `dcterms:isReplacedBy` pointing to v4.

When to use same-IRI versioning (ArchiMate approach) vs separate namespaces (LeanIX approach):

- **Same IRI** — when element semantics are stable and the new version adds or refines without
  breaking existing class meanings. Model data works with either version.
- **Separate namespaces** — when the new version changes class hierarchies, renames concepts,
  or alters the meaning of existing IRIs. Model data from v3 cannot be loaded against v4
  without migration.

## Files

| File | Version | Status | Description |
|---|---|---|---|
| `leanIX-v4-onto.ttl` | 4.3.1 | **Current** | 15 fact sheet types, 28 documented subtypes + 21 relationship types (three-declaration pattern) + the fact sheet attributes |
| `leanIX-v3-onto.ttl` | 3.0.0 | Deprecated | v3 fact sheet types, elements only |
| `leanIX-metamodel.ttl` | 0.2.0 | Current | v4 manifest, and home of the version-free `lmmmm:LeanIXFramework` |
| `leanIX-v3-metamodel.ttl` | 0.1.0 | Current | v3 manifest — what a v3-shaped workspace conforms to |
| `leanIX-tax.ttl` | — | Current | Fact sheet and relationship types classified by architecture layer |
| `leanIX-shapes.ttl` | 0.3.0 | Current | Fact sheet naming for both the v4 and v3 `FactSheet` roots, v4 attribute value sets and cardinality, and one endpoint shape per relationship type |
| `leanIX-viewpoints.ttl` | 0.2.0 | Current | Five v4 viewpoints, from application portfolio to transformation roadmap |
| `leanIX-notation.ttl` | 0.2.0 | Current | Local visual convention for all 43 current fact sheet types and subtypes |
| `leanIX-deliverable-templates.ttl` | — | Current | Application portfolio report, transformation plan document |
| `icons/glyphs/*.svg` | — | Current | The twelve badge glyphs the notation names, one per fact sheet type it gives one to; 16 × 16, drawn in `currentColor` |

### One framework, two metamodels

`lmmmm:LeanIXFramework` is minted once, in `leanIX-metamodel.ttl`, and carries no version in
either its IRI or its label — it is the SAP LeanIX product, not a release of its meta model. Both
`lmmmm:LeanIXv4` and `lmm3mm:LeanIXv3` point `arch:basedOnFramework` at it, so "every model in a
LeanIX-shaped language" is one hop and does not grow an enumeration with each release, while
"conforms to v4 specifically" stays answerable through `arch:modelConformsToMetamodel`. See
[DD-25](https://meta.linked.archi/docs/guide/design-decisions/#dd-25-one-archframework-iri-per-language-family).

A v3 workspace previously had nothing to conform to: the ontology was published and the shapes
targeted it, but there was no `arch:Metamodel` individual, so a converter reading a v3 workspace had
to name v4 and be wrong, name nothing, or mint an IRI with nothing behind it.

## v4 Fact Sheet Types

The twelve default types and three optional types are classified by architecture layer:

| Layer | Default fact sheet types | Optional fact sheet types |
|---|---|---|
| Strategy & Transformation (across all layers) | Objective, Platform, Initiative | — |
| Business Architecture | Organization, Business Capability, Business Context | — |
| Application & Data Architecture | Data Object, Application, Interface | Data Product, Contract |
| Technical Architecture | Provider, IT Component, Tech Category | System |

| Parent type | Documented subtypes |
|---|---|
| Application | Business Application, AI Agent, Microservice, Extension |
| Business Context | Business Product (`lmm:Product`), Customer Journey, Process, Value Stream, ESG Capability |
| Initiative | Idea, Program, Project, Epic |
| Interface | Logical Interface, API, MCP Server |
| IT Component | SaaS, PaaS, IaaS, Software, Hardware, Service, AI Model |
| Organization | Business Unit, Customer, Region, Legal Entity, Team |

Microservice, Extension and ESG Capability are optional subtypes. Business Application, AI Agent and
MCP Server are default in new workspaces created after **May 11, 2026**; AI Model is default in new
workspaces created after **October 29, 2025**. The current prose documentation governs availability:
the downloadable diagram still draws some of these as optional. The diagram's optional relationships
remain optional even when their endpoint types are now default.

The taxonomy records availability in separate SKOS collections (`DefaultFactSheetTypes`,
`OptionalFactSheetTypes`, `DefaultFactSheetSubtypes`, `OptionalFactSheetSubtypes`), preserving each
type's architecture layer. The notation is a Linked.Archi visual convention, not a claim to
reproduce SAP's diagram colors.

For compatibility, the existing `lmm:Product` IRI now has the preferred label **Business Product**;
SAP's subtype is not renamed in exported labels. `lmm:Service` also carries the alternative label
**Services**, used by SAP's overview table.

## v4 Relationship Types (one per label of SAP's meta model diagram, three declarations each)

| SAP label | Predicate | Qualified Class | Pairs (source → targets; * optional in Meta Model v4) |
|---|---|---|---|
| supports | `lmm:supports` | `lmm:Supports` | Application → BusinessCapability, BusinessContext; Platform → Objective; Initiative → Objective; BusinessCapability → Platform; DataProduct → Initiative *, BusinessCapability *; Provider → Initiative; Microservice → BusinessApplication *, Extension * |
| uses | `lmm:uses` | `lmm:Uses` | Application → ITComponent; Organization → Application, DataProduct *; Interface → ITComponent; System → ITComponent * |
| owns | `lmm:owns` | `lmm:Owns` | Organization → Objective, Initiative, BusinessContext, ITComponent; Team → Microservice * |
| affects | `lmm:affects` | `lmm:Affects` | Initiative → Platform, Application, BusinessContext, DataObject, Interface, ITComponent, TechCategory, System *, ESGCapability * (inherited through BusinessContext) |
| improves | `lmm:improves` | `lmm:Improves` | Objective → BusinessCapability, ESGCapability *; Initiative → BusinessCapability |
| provides | `lmm:provides` | `lmm:Provides` | Application → Interface; Provider → Contract * |
| consumes | `lmm:consumes` | `lmm:Consumes` | Application → Interface, DataProduct * |
| CRUD | `lmm:crud` | `lmm:Crud` | Application → DataObject |
| transfers | `lmm:transfers` | `lmm:Transfers` | Interface → DataObject |
| offers | `lmm:offers` | `lmm:Offers` | Provider → ITComponent |
| belongs to | `lmm:belongsTo` | `lmm:BelongsTo` | ITComponent → TechCategory |
| implements | `lmm:implements` | `lmm:Implements` | ITComponent → Platform |
| runs | `lmm:runs` | `lmm:Runs` | Platform → Application |
| runs on | `lmm:runsOn` | `lmm:RunsOn` | Application → System *; AIAgent → BusinessApplication * |
| is associated with | `lmm:isAssociatedWith` | `lmm:IsAssociatedWith` | BusinessContext → BusinessCapability; BusinessCapability → ESGCapability * |
| produces | `lmm:produces` | `lmm:Produces` | Application → DataProduct * |
| realizes | `lmm:realizes` | `lmm:Realizes` | DataProduct → DataObject * |
| derives from | `lmm:derivesFrom` | `lmm:DerivesFrom` | DataProduct → DataProduct * |
| is attached to | `lmm:isAttachedTo` | `lmm:IsAttachedTo` | Contract → Application * |
| powers | `lmm:powers` | `lmm:Powers` | Extension → BusinessApplication * |
| Fact Sheet Hierarchy | `lmm:parentOf` | `lmm:FactSheetHierarchy` | FactSheet → FactSheet of the same type |

Which pairs each type admits is a relationship shape in `leanIX-shapes.ttl` — one permitted
(source, targets) row per source type, in the pattern of the ArchiMate relationship shapes — so a
modelling tool offers each only between the fact sheet types the meta model draws it between, and
validation reports any other pair. `arch:domainIncludes` and `arch:rangeIncludes` on each predicate
list the types at each end, advisory by construction (DD-8).

A few notes on where a LeanIX export and a naive reading of the meta model part company:

- **One type per label, several pairs.** SAP's diagram draws *supports* from an application to a
  capability, from a platform to an objective and from a capability to a platform; that is one
  relationship type, `lmm:supports`, admitting each pair the diagram draws — not one type per pair.
- **Each points the way the diagram draws it.** An initiative *supports* an objective; a provider
  *offers* an IT component; a platform *runs* an application. LeanIX exports a relation from both
  ends (`relProviderToITComponent`, `relITComponentToProvider`); a converter maps both fields onto one
  edge in the diagram's direction.
- **Provider and consumer are different relationships.** LeanIX gives an interface one provider
  application and any number of consumers, and an integration map is unreadable without that
  asymmetry: `lmm:provides` (`relInterfaceToProviderApplication`) and `lmm:consumes`
  (`relInterfaceToConsumerApplication`).
- **Data is CRUD from an application and transfers from an interface.** An application creates,
  reads, updates or deletes a data object (`relApplicationToDataObject`); an interface transfers one
  (`relInterfaceToDataObject`) — two relations in the diagram, two types here.
- **The hierarchy is a same-type structural relation.** Every fact sheet type is hierarchical, and
  `relToParent`/`relToChild` are the two ends of one edge — the thing a capability breakdown, an
  organizational structure and an IT component tree are all made of. `lmm:parentOf` runs parent →
  child, and only between two fact sheets of one type, which a shape checks. Emitting `skos:broader`
  from child to parent alongside it is worthwhile and costs nothing, since a consumer that
  understands SKOS then gets the tree without knowing anything about LeanIX — but it is additive,
  not a substitute: `skos:broader` carries no relationship resource, so nothing about the edge can be
  typed, annotated or validated through it.

## Fact Sheet Attributes

A fact sheet is mostly attributes. Those that already have a published home keep it — `id` is
`dcterms:identifier`, `displayName` is a language-tagged `skos:prefLabel`, `description` is
`skos:definition`, `createdAt`/`updatedAt` are `dcterms:created`/`dcterms:modified` — and the rest are
declared here:

| LeanIX | Term | Shape |
|---|---|---|
| `status` | `lmm:factSheetStatus` | `lmm:StatusActive`, `lmm:StatusArchived`, `lmm:StatusBroken` |
| `completion` | `lmm:completion` | `xsd:decimal`, 0..1 |
| `lifecycle.asString` | `ap:atLifecycleStage` | an `ap:LifecycleStage` |
| `lifecycle.phases[]` | `lmm:hasLifecyclePhase` → `lmm:LifecyclePhase` | `ap:atLifecycleStage` + `lmm:phaseStart` |
| `subscriptions[]` | `lmm:hasSubscription` → `lmm:Subscription` | `lmm:subscriber`, `lmm:subscriberEmail`, `lmm:subscriptionType`, `lmm:subscriptionRole` |
| `tags[]` | `lmm:hasTag` → `lmm:Tag` | `lmm:tagName`, `lmm:tagGroup` |
| workspace-defined fields | *none, deliberately* | per-tenant — use a namespace you own |

Four decisions in there are worth knowing, because each one had a more obvious alternative:

- **Lifecycle stages are not LeanIX terms.** `ap:Plan`, `ap:PhaseIn`, `ap:Active`, `ap:PhaseOut` and
  `ap:Retired` in the [Architecture Processes extension](https://meta.linked.archi/arch-processes) were derived
  from SAP LeanIX's own lifecycle documentation, and each carries a `skos:closeMatch` to the anchor it
  came from — so a converter resolves a phase token by kebab-casing it (`phaseIn` → `#phase-in`) and
  matching that anchor. Minting `lmm:` stages would copy the vocabulary the original was lifted from,
  and would cost the query that reuse buys: "every asset in phase-out" then spans LeanIX, ArchiMate
  and Backstage data in one pattern instead of three.
- **Status and subscription type are named individuals, not strings.** An individual carries a label,
  a definition and a `skos:notation`, can be mapped to an external vocabulary and can be
  dereferenced; a literal `"ACTIVE"` carries none of that, and a typo in it is indistinguishable from
  a new value. See
  [DD-23](https://meta.linked.archi/docs/guide/design-decisions/#dd-23-enumerated-state-vocabularies-as-named-individuals).
  Neither vocabulary is closed with `owl:oneOf` and neither property is `owl:FunctionalProperty` —
  "at most one, from this list" is enforced in `leanIX-shapes.ttl`, where a consumer can replace it.
- **Phases, subscriptions and tags are nodes, not flattened properties.** Two subscribers flattened
  onto a fact sheet produce two addresses and two types with nothing pairing them up; two phases
  produce two dates with nothing saying which stage each belongs to. A tag's group is what makes its
  name mean anything — `Cloud` in `Hosting` is not `Cloud` in `Strategy`.
- **No `lmm:factSheetType`.** `rdf:type` carries the class, the matching taxonomy concept is
  reachable from it through `rdfs:seeAlso` in `leanIX-tax.ttl`, and what neither records — what a
  workspace calls a type it renamed or added — is what the verbatim `dcterms:type` literal is for.

None of the object properties above take the qualified relationship treatment. The three-declaration
pattern is for the relationship types in the palette, the edges an architect draws between fact
sheets; a subscription is attribute structure hanging off one fact sheet.

## Coverage and modeling guidance

Checked on **2026-11-16** against the [SAP meta model page](https://help.sap.com/docs/leanix/ea/meta-model),
the individual modeling guidelines and SAP's [downloadable diagram XML](https://d.dam.sap.com/a/TFZhXtR?rc=10&doi=SAP1273133).
The profile covers all **51 distinct directed pairs** in that diagram after splitting combined
labels such as “provides / consumes”, plus same-type parent/child relationships for all 15 types.
The source XML hash and edge IDs are recorded in the conformance fixture. Two free endpoints
(Organization → Data Product and Data Product → Business Capability) and one unlabelled edge
(Initiative → Interface) were resolved against the published diagram and its geometry.

- Hierarchies connect fact sheets of the same base type: a Program may be the parent of a Project,
  both Initiatives. The endpoint shapes check type compatibility. They do not enforce acyclicity or
  the standard one-parent limit; workspace extensions can also change hierarchy configuration.
- Link Microservices to Business Applications through `lmm:supports`, not through parent/child:
  SAP recommends a many-to-many relationship for this connection. Use `Team → owns → Microservice`
  for the optional ownership relation shown in the diagram.
- A workspace can customize types, subtypes, attributes and relations. The diagram profile is not a
  complete workspace API schema: general requires/required-by and successor/predecessor relations,
  and tenant-specific relations, require additional explicit mappings.
- Relationship predicates combine pairs with the same diagram label. Optionality and subtype
  restrictions therefore belong to the individual pairs, not to a blanket flag on the predicate.

## Converter

[`leanix2linkedarchi`](https://github.com/linked-archi/converters)
implements the mappings above for a Linked.Archi LeanIX fact sheet export. It emits the qualified
relationship resources, canonicalizes hierarchy direction, adds `skos:broader`, resolves the published
lifecycle vocabulary, and reports unmapped workspace types and relations. A fact sheet inventory alone
does not imply that the workspace has no diagrams: views are emitted only when a separate diagram export
is supplied with `--diagrams-export`, and those views intentionally carry membership but no geometry.
Use the converter's `mapping-report --fail-on-unmapped` command when a pipeline must prove that a tenant's
customized meta model is fully covered.

The modelling recommendations in this README describe the published ontology. They become converter
behavior only where the export contains the required fields and the converter documentation says they are
implemented; tenant-specific fields still require explicit type mapping.

## Validation

The site integration profile validates a LeanIX example model and the diagram conformance fixture against these shapes,
plus `core-shapes`. Data rather than the ontology, because every LeanIX shape targets
instances — naming, attribute value sets, cardinality, relationship endpoints — so running the
ontology as data would match no targets and pass vacuously.

Three kinds of rule are enforced. **Naming**: every fact sheet carries a language-tagged
`skos:prefLabel`, in both the v4 and v3 namespaces. **Attribute values**: the status and subscription
type vocabularies are closed here rather than in OWL, along with the 0..1 range on completion and the
requirement that a dated phase carry both a stage and a date. **Relationship endpoints**: one shape
per relationship type listing the pairs of fact sheet types it admits, so a mapping-table bug that
put a `lmm:Offers` between two Applications is reported instead of validating clean. Cardinality is not repeated — `core-shapes` already requires
exactly one `arch:source` and one `arch:target` — and the endpoint shapes run at default severity so
that an unfetched far end reads the same in both documents.

The diagram fixture exercises all 21 relationship classes, every diagram pair, every documented
subtype and all 15 same-type hierarchies. A separate negative fixture
must report exactly ten expected endpoint violations, including reversed directions and pairs that
would be admitted by overly broad Application or Organization rules. The
catalog query independently checks all 43 current
element classes against SAP's inventory, including their parents, layers, availability collections
and notation descriptors, and checks each relationship's three declarations and taxonomy entry.

That example landscape is assembled from the examples SAP's own documentation gives for each fact
sheet type, and it says per element which page each name came from. It also separates what is
documented from what is invented: the fact sheet names, the tag group `Application Hosting` with its
On-Prem/SaaS/PaaS/IaaS values, the three status values, the three subscription types and the five
lifecycle phases are documented; completion ratios, identifiers, email addresses and all dates but
one are illustrative, and the model's `skos:editorialNote` says so.

To validate your own export, use it as the data graph. Load the Core and LeanIX shapes, the Core ontology, the Architecture Processes extension, and both LeanIX ontologies.

## Sources

Fact sheet classes and unqualified and qualified relationship types carry source links to SAP documentation.
Legacy local extensions are explicitly marked as such. Those URLs use
`help.sap.com/docs/leanix/ea/…`, which is where the LeanIX documentation now lives: `docs-eam.leanix.net`
issues a `301` to it, and the redirect target is not always the obvious rename —
`docs/factsheets` becomes `fact-sheets`, `reference/manage-subscriptions-for-a-fact-sheet` becomes
`managing-fact-sheet-subscriptions`, and `docs/manage-subscription-roles` becomes `subscription-roles`.
When adding a source, resolve the redirect rather than guessing: `help.sap.com` is a single-page
application that answers `200` for paths that do not exist.

## References

- [SAP LeanIX Meta Model](https://help.sap.com/docs/leanix/ea/meta-model)
- [SAP LeanIX Fact Sheets](https://help.sap.com/docs/leanix/ea/fact-sheets)
- [Linked.Archi Core Ontology](https://meta.linked.archi/core)
- [Design Decisions](https://meta.linked.archi/docs/guide/design-decisions/)

## Contributing

Changes follow the [contributor rules](https://github.com/linked-archi/meta-index/blob/main/AGENTS.md) of `meta-index`, which validates these files and builds [meta.linked.archi](https://meta.linked.archi/) from them.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
