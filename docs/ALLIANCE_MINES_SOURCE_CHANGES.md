# Alliance Mines: Source-Code Change Inventory

Every AGR source change to the five InterMine mines, since each fork or import, by repo and area. Drafted 2026-12-31 from each repo's git history, read-only.

## How to read this

- Scope: AGR customizations only. For FlyMine and WormMine the upstream InterMine history is excluded; only the divergence from the fork point is listed.
- Grounding: commit hashes (short), dates, and file paths come from the local checkouts. Release dates come from ops notes, not the repos, and are marked unverified where used.
- Redaction: this repo is PUBLIC. No IP addresses, RDS endpoints, AWS account, ECR registry, or credentials appear here. Infrastructure values live only in host config.

## Framework versions and baselines

| Mine | Mine repo | Loaders repo | InterMine | Fork type | Baseline | Branch |
|---|---|---|---|---|---|---|
| AllianceMine | alliance-genome/alliancemine | alliance-genome/alliancemine-bio-sources | 5.1.0 | AGR-native | 2020-07-13 | feature/worm-genetic-position |
| FlyMine | intermine/flymine (fork) | intermine/flymine-bio-sources (fork) | 5.1.0 | upstream fork | 2022-08-26 (mine), 2022-01-20 (loaders) | master / agr/flymine-gapfill-sources / nuin fork |
| WormMine | WormBase/WormMine (fork) | WormBase/wormmine-bio-sources (fork) | 5.0.6 | upstream fork | 2024-03 (mine), 2022-04 (loaders) | im-293 |
| YeastMine | yeastgenome/yeastmine | yeastgenome/yeastmine-bio-sources | 5.1.0 | squashed import | 2024-05-02 | master + fix/template-defaults |
| MouseMine | nuin/mousemine-im5 | nuin/mousemine-bio-sources-im5 | 5.1.0 | 1.x port | 2026-05-05 | master, tags rc1/rc2 |

No repo carries git tags except MouseMine (`im5-5.1.0-rc1`, `im5-5.1.0-rc2`). Release numbering for the other four lives in ops notes, not the code.

---

## AllianceMine

AGR-native mine, 271 commits (mine) and 264 (loaders) from 2020-07-13. Local `master` stops at 2024; all 2026 work sits on `feature/worm-genetic-position` and `alliancemine-9.2.0.im2`. Started from a YeastMine-derived layout (`alliancemine.properties:2` keeps a stale `eproject.subTtle` with SGD text). No mine-side Java; all custom Java is in bio-sources.

### Data model (bio-sources)
- Model is `alliancemine-global_additions.xml` (bio-sources root), 162 classes, plus 93 per-source `*_additions.xml`.
- Added classes: Allele (:15), AlleleInteraction (:41), Variant (:130), VariantConsequence (:144), VariantDetails (:152), Complex (:201), ComplexEvidence (:217), DiseaseAnnotation (:262), Strain (:468), Homologue (:516), Interaction family (:541-594), CRISPRScreenResult (:810), Molecule (:821), CRISPRScreen (:1152), Construct (:1157).
- `Gene.geneticPosition` String added `cdd8b7d` (2026-12-02).
- Model commits: `a0e4eff` OBO URIs for 39 classes, `4cd8c65` 4 String→Boolean, `2a951d0` UniProt/InterPro, `65a42d7` Strain/Molecule/CRISPR, `1b730c9` 15 reverse references, `bb205f7` MRNA UTR refs, `22af03c` Pathway/Protein pairing, `45da8f5` screenId→screenIdentifier, `23c52fe` drop duplicate Protein.ecNumber.
- Mine `dbmodel/resources`: `class_keys.properties` (`95c7550`, `3fd3a53`), `genomic_priorities.properties` (66 lines, `5087a88`, `af384f0`, `50efb93`, `854dbd6`), `keyword_search.properties` drops Author/interaction/evidence classes (`395624d`, `c0cc7d5`).

### Bio-sources (loaders)
- 63 source modules, ~46 custom converters, 3 BioDBConverter (SgdConverter, SgdComplementationDbConverter, SgdComplexesConverter).
- 31 `alliance-*` API/FMS sources: alliance-genes (`7a4f7f2`, 2020-07-17), alliance-disease, alliance-alleles, alliance-orthologs, alliance-expression, alliance-genetic/molecular-interactions, alliance-phenotypes, alliance-paralogs (`1385780`), alliance-variants, alliance-crispr-screens, alliance-alphafold, alliance-string (`19d95a2`), alliance-chembl, alliance-chromosome-lengths (`2fac1c6`, NCBI Datasets), alliance-mouse-strains and alliance-worm-rnai (`3dc03bb`, cross-mine federation).
- SGD set: sgd, sgd-gff, sgd-gff-utr, sgd-db-utr, sgd-complementation(-db), sgd-complexes, sgd-protein-properties, sgd-protein-ntermini.
- Fetch tooling: `scripts/` holds 33 `fetch_*`/`extract_*` plus `fetch_all.py` (`0e78437`), release guard (`1892e3e`), curation-DB extractors (`38a2c90`, `f46c9ec`, `cc6cb4e`).
- 2026-10 rc1 fixes (PRs #14-#25): taxon guards (`90d711e`, `8a8ef27`), both-orientation interactions (`60f2cb0`), AllianceGenes chromosome handling (`705c85b`), SGD/AGR dedup keys (`5d52f0b`), GOEvidenceCode.annotType (`0ceca5f`).
- Current branch adds worm-genetic-position: `WormGeneticPositionConverter.java` sets geneticPosition (line 79), prefixes WBGene with `WB:`, merges on primaryIdentifier + taxon 6239; fetcher `scripts/fetch_wormmine_genetic_map.py` keeps ~27,955 cM values (`cdd8b7d`, 9 files, +222).

### Webapp and webconfig
- `webconfig-model.xml` (680 lines), 89 default templates. 2026-10 fixes: Integer/Boolean column types (`8cbdc9d`), `/cdn` absolute asset URLs (`1c9b14e`, `3c2dd6d`), single DiseaseAnnotation entry (`a853744`), templates return rows (`16fd23d`, `2b4cee3`, `49c55e2`), WAR packs one entry per path (`a1947fe`, rc1 held 76 twice).
- Template categories for WM/FM/MM (`6ff7e05`) are on `alliancemine-9.2.0.im2`, not this branch.

### Build and config
- Root `gradle.properties` `-Xmx48g`. Framework moves: IM 4.2 (`54abc15`, 2020-12), 5.0.0 (`615fca7`), 5.0.7 (`b10f89b`), 5.1.0 (`3df1db9`, 2022-11-11).
- `project.xml` 583 lines, 82 source blocks. FASTA for WB/FB/ZFIN/MGI/RGD/X.trop/X.laevis (`7bce67d`), SGD GFF under taxon 559292 (`97ae8a9`), worm-genetic-position block (`69c33e7`).
- `alliancemine.properties`: `project.releaseVersion=6.0.0` is stale (2026 builds named 9.x), `webapp.baseurl`/`sitePrefix` are localhost placeholders.

### Postprocess
- No custom Java. 17 standard steps (`project.xml:550-580`): create-chromosome-locations-and-lengths, create-references, make-spanning-locations, create-utr-references, do-sources, intergenic/overlap/flanking steps, populate-child-features, transfer-sequences, attribute-indexes, summarise-objectstore, autocomplete-index, search-index, update-data-sources. First three + UTR from `15b0bd6`; intergenic/overlap/flanking re-enabled `d739305` (PR 4).

### Release history
- 2020-07: init + alliance-genes. 2021-2022: IM 5.0.0→5.1.0, expression and homology tabs. 2024: build/load scripts, Solr, SGD sources, production PR #10. 2026-04/05: API-backed `alliance-*` rewrite + allele/variant/disease/CRISPR/STRING/AlphaFold/ChEMBL. 2026-10: 9.2.0 rc1 fixes. 2026-11: template categories (im2). 2026-12-02: worm-genetic-position.

---

## FlyMine

Fork of Micklem-lab intermine/flymine. AGR delta: 16 non-merge commits (mine) and 19 (loaders), 2026-06-01 to 2026-11-05. Net result: a FlyBase-only build with 9 lean FlyBase gap-fill sources, 9 Alliance 9.2.0 sources, an Aberration/Balancer model, and priority rules. The Alliance converters exist only on `nuin/master` (`624caace`) and `nuin/master` loaders (`aea0199`); local `master` and `agr/flymine-gapfill-sources` lack them.

### Data model (loaders)
- `flybase-aberrations_additions.xml`: Aberration and Balancer extend Allele (:34, :47); collections deletedGenes/duplicatedGenes/breakpoints (:36-38), composedOfAberrations (:48), carriedAlleles (:40,:51); reverse refs Gene.deletedByAberrations/duplicatedByAberrations (:56,:59), Allele.carriedByAberrations/carriedByBalancers (:67,:69). ComplementationResult and CytologicalBand added `12152b3`.
- `flybase-allele-descriptions_additions.xml:22-30`: Allele.description, Allele.descriptionReferences, Publication.primaryIdentifier.
- `flybase-transgenic-constructs_additions.xml:30-51`: TransgenicConstruct extends BioEntity, 7 attributes, componentAlleles/alsoCarriesGenes, reverse refs on Allele and Gene.
- 9 `alliance-*_additions.xml` (123 lines each) copied from AllianceMine 9.2.0 (`15790b1`, 2026-11-05): DiseaseAnnotation, DiseaseEvidence(Code), ECOTerm, Variant, VariantConsequence, VariantDetails, Paralogue.

### Bio-source converters (loaders)
- `FlybaseAberrationsConverter.java` (462 lines): synonyms → Aberration/Balancer, deletion/duplication, curated composition (`fbba_to_fbab.tsv`), cytological breakpoints from chado TSV (`98c7443`..`74ef170`, 2026-06).
- `FlybaseAlleleDescriptionsConverter.java` (181 lines, `945598d`): replaces the upstream `flybase-alleles` source that threw ArrayIndexOutOfBounds on the FB2026_01 21-column file; merges description + FBrf publications.
- `FlybaseAlleleStubsConverter.java` (176 lines, `fa46e6b`): FBal→FBgn map; the FB2026_01 file has 305K FBals vs 239K in chado, the ~66K gap is transgene-vector alleles chado drops.
- `FlybaseTransgenicConstructsConverter.java` (275 lines, rewritten `d154e0a`): groups the 17-column allele-centric file by FBtp.
- Gap-fill sources (`3211075`, 2026-10-05), merge by identifier into chado items: flybase-gene-descriptions (171), flybase-protein-symbol (122), flybase-gene-crossreferences (155, key subject+identifier+source), flybase-human-orthologs (184). Copied from the build host so they are not lost.
- 9 `alliance-*` converters copied unchanged from alliancemine-bio-sources `8a48738` (`15790b1`): alliance-orthologs (187), alliance-paralogs (158), alliance-disease (678) + detail + alleles, alliance-genetic/molecular-interactions (266/281), alliance-variants (272), alliance-gene-descriptions (131). Checkstyle off; unit tests need the bio-test DB and were not run.
- `32fcc50` adds SOTerm/Ontology keys to the 5 modules that lacked them (alliance-paralogs had created a second "Sequence Ontology").

### Build, project.xml, priorities (mine + loaders)
- Loaders `settings.gradle` +16 (gap-fill) then +34 (alliance). Each module `build.gradle` 22-25 lines. Every AGR source pinned `version="4.2.0"` (`f8fd0cd4`); without it Gradle resolves the nonexistent `5.1.+`.
- Mine `project.xml` +201: FlyBase-only, 32 `disabled 2026-...` blocks. Disabled with reasons: protein2ipr (17 GB gz needs a converter patch), fbbt (upstream OBO converter ran 1h52m with no output), pubmed (NCBI eutils fails at 144K pubs without a key), flybase-alleles (converter throws on FB2026_01). Data paths moved `/micklem/data` → `/root/data` (`6babf295`). chado-db sources restored/re-enabled; `others` switched to 10 numeric taxon IDs (`d0e27dc5`).
- `genomic_priorities.properties`: SequenceFeature.sequenceOntologyTerm extended with AGR sources; SOTerm.ontology/Ontology pinned `so` first (`ba5d93ce`, extended `85842caf` after alliance-disease field collision); Allele.sequenceOntologyTerm own entry (`d0e27dc5`); DiseaseAnnotation.uniqueId across 3 alliance sources (`019f39c3`).
- Webapp `webconfig-model.xml` +48 (`70654f33`): Aberration and Balancer report pages, Gene inline deleted/duplicated lists. 4 Java files deleted (`f8fd0cd4`, 537 lines: ChartRenderer, MicroArrayHelper, GeneMicroArrayDisplayerController, FlyAtlasDisplayer) serving disabled sources. Open item: FlyAtlas/MicroArray/RNAi webconfig and templates left in place, would 500 the report pages.
- Postprocess: unchanged from upstream; runs through the builder repo.
- Alliance data prep: `scripts/prepare_alliance_data.py` (fly rows only) rewrites CURIEs to bare FBgn/FBal so rows merge into chado.

### Release history (ops notes, unverified against repos)
- v1-2026-08 (FB2026_02): live 2026-08-26, June Phase 1-2 work + gap-fill rc2/rc3.
- v1-2026-10 (FB2026_03): live 2026-10-06.
- v1-2026-11: rc4 live 2026-12-02, Alliance 9.2.0 fly subset (`019f39c3`, `15790b1`). No repo tag marks any release; tag `nuin/master` before publishing.

---

## WormMine

Fork of WormBase/WormMine. Target data release WS298. AGR divergence: ~55 bio-sources commits and ~60 mine commits (2026-11-08 to 2026-12-11), on top of a 2024-2025 trickle of 7 small commits. Adds 11 converters/source types, a WS298 model, and a Docker deployment. `im-293` is WormBase's numbered-branch naming, not an InterMine or WS version. Builds against InterMine 5.0.6.

### Data model (bio-sources, wormbase-acedb)
- One shared `wormbase-acedb_additions.xml` (+843) + keys for all wormbase-acedb sources (`a95d13cfc`).
- Allele WS298 fields: HGVSg, worst VEP impact/consequence, flanks, insertion, transposon family; AlleleTranscriptEffect per transcript (`ac40e4ce8`, `404cd0268`).
- Phenotype annotation: paternalEffect, penetrance Range, observed flag on Allele and RNAi (`5a512278c`, `6c194fa12`).
- New classes: Rearrangement, Antibody, Person, HomologyGroup, Feature (`8bcedd81e`); Rearrangement inside/outside links (`7e4526cc3`); PreMiRNA extends Transcript (`f2009e7a4`); Homologue from Ortholog/Paralog (`e2d35b7ef`).
- Mine side: drop Protein.key_secondaryidentifier (`ed09584`), WS298 class keys (`1fc1c36`), celegans-gff3/cds-fasta keys (`77b89a8`).

### Bio-sources: new converters
- uniprot-worm: `UniprotWormConverter.java` (1,727 lines), canonical isoform, fails hard on missing canonical.file (`551d04e81`, `18640924c`).
- protein2ipr-worm: `Protein2iprWormConverter.java` (365), gz input (`551d04e81`).
- worm-reactome, worm-pubmed, worm-ppi (`WormPpiConverter.java` 686; BioGRID + IntAct, DOI→PMID fallback `549a4feca`).
- alliance-gene-descriptions (215), alliance-disease (343), alliance-orthologs (`AllianceOrthologsConverter.java` 379, reverse Homologue like Panther), alliance-gene-symbols (194, prefixed FB:/SGD:/ZFIN: id as identifier Synonym).
- wormmine-entrez-organism (354): skips Organisms without taxonId (stock class sent null to NCBI esummary for strain species).

### wormbase-acedb converter changes
- `WormbaseAcedbConverter.java` +1,105 lines: reads `.xml.gz` UTF-8 (:185), constant-time collection adds (`519ac75fa`, `db0484be0`), synonym/xref/join mapping keys, `homologue.skip.species` property (:1273), skips Synonym/CrossReference over 1,000 chars (WS298 HGVS protein names reach 8,009 and broke the Variation load, `9e2cb53fc`).

### project.xml, priorities, webapp
- `project.xml` +422, 83 source lines, WS298 data entity (:5). AceDB sources split; Strain loads in 8 chunk JVMs `wb-acedb-strain-1..8` (`1bbe209`); protein sources uniprot-worm/interpro/protein2ipr-worm; alliance-orthologs + diopt-orthologs (same converter, DataSet "DIOPT orthology 9.1"); entrez-organism type → wormmine-entrez-organism (`2d9f9e9`).
- `genomic_priorities.properties` 100 lines changed; wb-acedb-paper wins shared fields; keyword_search skips AlleleTranscriptEffect and single-base Allele fields.
- `webconfig-model.xml` +220 WS298 class config (`1fc1c36`); GO enrichment excludes negated annotations (`0a5ca08`); aspects Interactions/Disease/Pathways (`c4efa97`). Footer/layout localised from WormBase to the AGR site (`44cd3f1`, 2025-07).

### Build, deploy, prep (Perl/Python under support/)
- Docker container for Solr + Tomcat + external Postgres (`a07e841`, 2025-11-14). `run_full_build.sh` with DB guard, model check, per-source gradle, `FEATURE_DROP_METHODS` (`1fc1c36`), `--jvm-opts` (`c5db8af`), `--fail-on-rejects` (`245bd68`).
- `support/scripts/deploy/` guarded downloads, `split_deploy/` 34 per-class prep scripts + `strain_chunks.py`. `purge_protein.py` replaces XML::Simple purge (5 h → minutes). Gene reference filter drops unloaded-gene refs (`5dfe631`). `support/pubreact/`, `support/alliance/` (prepare_alliance_data.py, prepare_panther.py), `support/diopt/`, `support/properties_xpath/` (30 files), `support/scripts/wb-acedb/` (~40 files + selftests).
- No custom postprocess Java; InterMine steps unchanged; post-build clean-up `post_build_datasets.sql`.

### Release history
- No tags. 2024-03 to 2025: project.xml edits, https FTP, footer localisation, Docker. 2026-11-08 to 2026-12-11: the WS298 push (model, converters, deploy rework). Largest day 2026-11-17 (~25 commits). Tips: WormMine `c4efa97` (2026-12-11), bio-sources `fe4f3aa0a` (2026-11-27). Unreleased; WS298 work is on im-293 only.

---

## YeastMine

Single squashed import commit per repo (2024-05-02), so the customization is read from the tree, not the diff. InterMine 5.1.0, BlueGenes 0.10.0-SNAPSHOT, Java 1.8. Model lives in bio-sources. One unmerged branch, `fix/template-defaults` (`dc94801`), changes 5 templates.

### Data model (bio-sources)
- `yeastmine-global_additions.xml`, 134 classes. SGD-specific: ARS, ARSConsensusSequence, Centromere, CentromereDNAElementI/II/III, X/Y'/W/X/Y/Z1/Z2 regions, MatingTypeRegion, SilentMatingTypeCassetteArray, uORF, Plus1TranslationalFrameshift, BlockedReadingFrame, TransposableElementGene, NotInSystematicSequenceOfS288C, Allele (:14), AlleleInteraction (:22), Interaction family, Complex/ComplexEvidence, Disease/DiseaseAnnotation/DiseaseEvidence, DOTerm, ECOTerm, GOSlimTerm, OrthologueEvidence, Regulation(Evidence/Summary), ProteinAbundance/HalfLife/ModificationSite/Property, Expression(DataSet/Score/Condition), PathwaySummary, LiteratureTopic, Complement, CausalRelationship.
- Mine `dbmodel/resources`: `class_keys.properties` (30 lines: Complex by identifier/name/systematicName, Phenotype by observable, Interaction by gene feature names), `genomic_priorities.properties` (SGD-first: SequenceFeature.sequenceOntologyTerm `sgd,*`; Publication `sgd,update-publications`; GOTerm `go-slim,go`; Gene.symbol `ncbi-gene,omim,*`), `keyword_search.properties` (core `yeastmine-search`, Gene boost 1.5, Protein 1.2).

### Bio-sources (loaders)
- `project.xml` lists 25 sources; `settings.gradle` includes 24 Gradle subprojects. SGD-specific: sgd (DB-backed `SgdConverter.java` 3,706 lines + `SgdProcessor.java` 810), sgd-gff ("SGD Transcriptome v1.0"), sgd-gff-utr, sgd-db-utr, sgd-complexes, sgd-protein-properties, sgd-protein-ntermini, sgd-complementation-db. Homology: fungi/cgob/cglabrata/pombe-homologs, homolog-genes, diopt-orthologs (ORTHOLOGY-ALLIANCE_COMBINED.tsv). disease (DiseaseConverter), go-annotation-db.
- Directories present but not registered: ensembl-compara, homologene, panther, treefam, psi-complexes, sgd-complementation.

### Webapp and webconfig
- `webconfig-model.xml` 60 classes (Complex "Molecular Complex", ORF, ProteinHalfLife, ProteinAbundance, DiseaseAnnotation, Complement, LiteratureTopic, NotPhysicallyMapped, NotInSystematicSequenceOfS288C, Telomere/ARS/Centromere/Retrotransposon/LongTerminalRepeat). Custom displayer `org.yeastmine.web.displayer.SpellExpressionDisplayer` (:605) replaces expressionScores. Only custom mine Java: `SpellDisplayer.java` (146), `SpellExpressionDisplayer.java` (173).
- 89 default templates (1,880 lines). `fix/template-defaults` (`dc94801`, 7 insertions, 14 deletions): AllGenes_Topic_Literature → "Reviews", Gene_Topic_Literature → "Primary Literature", Publications_Literature → "Reviews", Gene_Homologs data source → DiOPT, HumaGene_YeastGene_Complement default → HGNC:132.
- `bluegenes.env`: default mine YeastMine, namespace yeastmine, `HIDE_REGISTRY_MINES=true`.

### Build, config, postprocess
- `build.gradle` reads `~/.intermine/yeastmine.properties`, cargo 2.8.0, MySQL connector 5.1.6. `project.releaseVersion=v1.0 at Alliance`, `project.modSitePrefix=https://www.yeastgenome.org`, `webapp.path=yeastmine`, `project.standalone=true`. `webapp.baseurl`/`sitePrefix` localhost placeholders; data paths under `/data/intermine/` (working tree rewrites to home, need per-host re-pointing).
- No custom postprocess Java. Stock 12-step list (`project.xml:110-121`).

### Release history
- `project.releaseVersion=v1.0 at Alliance`, same on both branches. No tags, no changelog. One import commit + the unmerged 5-template branch.

---

## MouseMine

Port of MouseMine 1.x (mgijax) to InterMine 5.1.0, AGR-native forks `nuin/mousemine-im5` (mine, 30 commits) and `nuin/mousemine-bio-sources-im5` (loaders, 6 commits), from 2026-05-05. Tagged `im5-5.1.0-rc1` and `im5-5.1.0-rc2`. Port baseline `2d0659b` (initial commit), gap inventory `ca9f4fb`, wired to 5.1.0 `8a99493`.

### Build and framework
- Wire to InterMine 5.1.0 (`8a99493`); carry production rc4 load fixes into the port (`d028b51`); 5.1 FASTA property names + test-build runner + properties template (`e938358`); clean the model before builddb and verify additions (`1b08b89`).
- Loaders: gradle migration to IM 5.1 (`06b8211`); pin imVersion/bioVersion to 5.1.0, was 5.0.+ (`e270cdb`).

### Data model
- Restore MGI lncRNA gene subtypes missing from the 5.1 SO (`224ca8c`, `dbmodel/resources/mousemine_lncrna_additions.xml`).
- Type changes carried from 5.1: `OntologyAnnotation.subject` BioEntity→Annotatable, `Strain.genome`→features, `Organism.taxonId` Integer→String.

### project.xml and config
- `src.data.dir`/`src.data.file` must use `location=` in 5.1 (`1bfcc3f`); same for the 5 OBO sources, which 5.1 reads only via `location=` (`6ef0290`).
- Set osAlias on protein2ipr, required by the 5.1 converter (`d76705b`).
- Absolute path for update-publications output; relative `build/` resolved from the mine root (`89ac289`).
- `resolver.file.rootpath` → ETL entrez gene_info, needed by psi-intact for the 10090/9606 resolver (`f0b9fad`).

### Bio-source converters (loaders)
- mgi-fasta: return the first header token as the chromosome id, as 1.x did (`b53929f`).
- mgi-gff: override the 5.x 3-arg `makeSequenceItem` (`96346fc`).
- mgi-base: read strain chromosomes into a List before rewriting primaryIdentifier (`ce586c9`, rc2). `FixStrainChromosomePrimaryIds` stored inside a loop over a lazy executeSingleton result; each store auto-commits and bumps the ObjectStore sequence, failing the next 1000-row batch fetch with DataChangedException once strain chromosomes exceed 1000 (1554 in rc2). Matches the transaction-guarded pattern in `MgiBasePostprocess`.

### Dataloader and patches
- Stop re-executed load batches from proxying never-stored objects (`43666da`).
- Map NCBIfam (NF*) ids in protein2ipr; generic patched-jar installer (`9be4b24`, `patches/`).
- Build-time patched jars installed by `scripts/im5_test_build.sh`: bio-source-protein2ipr (Protein2iprConverter), intermine-integrate (ObjectStoreFastCollectionsForTranslatorImpl), bio-postprocess-create-chromosome-locations-and-lengths (CreateChromosomeLocationsProcess), plus the patched objectstore (`patches/intermine-objectstore/install_patched_objectstore.sh`).

### Postprocess and Solr (5.x fixes)
- Run postprocess one JVM per step; a single-JVM run leaked a 20-connection pool per step and exhausted the shared RDS (`ec79e2d`).
- Commit create-chromosome-locations every 50k features; debug harness for steps (`3e43c7a`); iterate with SEQUENCE_IGNORE so periodic commits do not fail the Results with "data changed" (`d606e8f`).
- In 5.x the Solr URLs live in `keyword_search.properties` and `objectstoresummary.config.properties`, not the mine properties (`3a47279`); `keyword_search` path `Publication.bioEntities`→`entities` or create-search-index fails to resolve it (`1b34084`).

### WAR and profile
- War stage writes `dist/mousemine.war` with WEBAPP_BASEURL override and Solr URLs injected (`63d63e9`); verifies the bio-webapp overlay after a Gradle stale-output cleanup emptied explodedWebApp (`8d401c4`); PROFILE_DB / SUPERUSER_ACCOUNT overrides (`73c2134`).
- 1.x→5.x userprofile migration SQL, `Publication.bioEntities`→`entities` (`47381ea`).

### Webapp and webconfig
- 1.8 list-upload lookups, JBrowse displayer, SES mail fix (`ddf1e47`); report.jsp/headMenu.jsp overrides rebased onto InterMine 5.1 (`486f3b6`); `hotfix_jsps_mm5x.sh` swaps JSPs into the deployed WAR without AppleDouble files (`039f950`, `ee3cec4`).
- webconfig: OntologyAnnotation subject shows primaryIdentifier for the 5.1 type change (`ee369c6`).

### crossReferences fix (rc1)
- `dbmodel/resources/obo_xrefs.properties` shadows the bio-core.jar copy, which in 5.x ships only `FBbt FMA MA WBbt ZFA` (`22cc10f`). EMAPA.obo xrefs are all MP-prefixed (6,720) and MammalianPhenotype.obo uses CL GO MGI Fyler, so the narrow list dropped them (EMAPA crossReferences 0, Mammalian Phenotype 96, vs 6,449 and 1,647 in 1.x). Adding `MP CL GO MGI Fyler` restores them.

### Release history
- rc1: mine `d84c65d`, loaders `acc2cd3` (obo_xrefs + webconfig + port). rc2: mine `d84c65d` re-tagged (code unchanged), loaders `1f09690` (adds the FixStrainChromosomePrimaryIds fix `ce586c9`). rc2 builds into fresh `mousemine_im5_test_51rc1*` DBs and `-51rc1` Solr cores.

---

## Build pipeline (agr_intermine_builder)

AllianceMine, FlyMine, WormMine, and YeastMine build through this repo's Docker pipeline (Dockerfile clones each mine by branch, `docker-entrypoint.sh`, checkpoint/resume, `create_solr_cores.py` copies a live core's `conf/` and registers it via CoreAdmin CREATE). MouseMine builds through its own `mousemine-master/scripts/im5_test_build.sh` in a throwaway JDK 8 container, not this pipeline. The MouseMine 5.1 cutover plan is `docs/MOUSEMINE_5_1_RELEASE_PLAN.md`; infrastructure reference is `docs/INFRASTRUCTURE_REFERENCE.md`.

## Caveats

- FlyMine and WormMine release numbering and WormMine `im-293` semantics are not in the repos; they come from ops notes and are unverified against the code.
- AllianceMine `project.releaseVersion=6.0.0` and YeastMine `v1.0 at Alliance` are stale relative to the named releases (AllianceMine 9.2.0, FlyMine v1-2026-11, MouseMine 5.1.0).
- The AGR work for FlyMine, WormMine, and YeastMine carries no git tags; release commits should be tagged before any of these is cut to production.
