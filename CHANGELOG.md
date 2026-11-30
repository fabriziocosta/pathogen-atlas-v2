# Changelog

## [2.0.42] - 2026-11-30

- Open the species map colored by Pathogenic Interest Index so it is immediately visible as the first color choice.

## [2.0.41] - 2026-11-30

- Add Pathogenic Interest Index as a selectable map colour alongside Pathogen index (fraction).

## [2.0.40] - 2026-11-30

- Show the Pathogenic Interest Index first in the green species-profile card, followed by the pathogen index fraction.

## [2.0.39] - 2026-11-30

- Add Pathogen index (fraction) as a selectable map colour while keeping the other two score options hidden.

## [2.0.38] - 2026-11-30

- Match Explorer search terms as whole words across species names, synonyms, and taxonomy while keeping inline autocomplete.
- Vertically align the coverage heading information icon with the title text.

## [2.0.37] - 2026-11-30

- Revise the Explorer feature set and definitions, rerun Jev domain questions, and remove pathogenicity estimate options from map colouring.

## [2.0.36] - 2026-11-30

- Place Feature plots and Custom Questions information icons inside their controls, remove the extra axis, zero-value, size, and PMID-filter icons, and add spacing below search and colour labels.

## [2.0.35] - 2026-11-30

- Reposition Explorer information icons before their labels, merge synonym help into taxonomy, and integrate the CSV and reset-view help icons into their buttons.

## [2.0.34] - 2026-11-30

- Capitalize the Explorer heading and add “i” popovers explaining its dataset, controls, metrics, map, features, and evidence sections.

## [2.0.33] - 2026-11-30

- Simplify the Explorer profile metrics to species publication count and pathogen index fraction, show the data generation date, and clarify the human bacterial pathogen scope and evidence labels.

## [2.0.32] - 2026-11-06

- Match V4's Custom Questions handoff window name and use pre-bundled NCBI Taxonomy IDs, removing the fragile per-click taxonomy lookup.
- Bundle validated NCBI taxonomy IDs for all bacteria in the V2 explorer and retain them when rebuilding the static dataset.

## [2.0.31] - 2026-11-06

- Open Custom Question Explorer in a fresh window for each handoff so stale windows cannot lose their opener connection.

## [2.0.30] - 2026-11-06

- Use simple GET requests for NCBI Taxonomy resolution to avoid browser CORS preflight failures.

## [2.0.29] - 2026-11-06

- Send Custom Question Explorer selections with validated NCBI Taxonomy IDs for Human and bacteria.

## [2.0.28] - 2026-11-06

- Add a single-row Custom Questions launcher beside the secondary plot axes, handing off visible non-gray Human–Bacteria points and their confirmed PubMed PMIDs to the Custom Question Explorer.

## [2.0.27] - 2026-11-06

- Remove the black drop shadow from the masthead bacterium mark to match V4.

## [2.0.26] - 2026-11-06

- Replace the secondary-plot plus button with a labeled “Feature plots” disclosure and chevron.

## [2.0.25] - 2026-11-04

- Add gray inline species-name completion with Tab acceptance and Enter search; tighten the taxonomy-source spacing.

## [2.0.24] - 2026-11-04

- Align coverage metric values at the top of their cells and vertically center taxonomy provenance beneath the metrics.

## [2.0.23] - 2026-11-04

- Bottom-align the Wikipedia and GBIF links with the species name.

## [2.0.22] - 2026-11-04

- Show the selected pathogen with a red circle and dotted crosshair in the secondary 2D plot, darken feature-score columns to improve standard-deviation mark contrast, and close color settings on outside click.

## [2.0.21] - 2026-11-04

- Center the feature-score legend in the profile panel.

## [2.0.20] - 2026-11-04

- Match V4's default color and selected bacterium, and color Atlas in the header dark green.

## [2.0.19] - 2026-11-04

- Add pathogenicity estimates and scores as numeric map color options, matching V4.

## [2.0.18] - 2026-11-04

- Use the V4 default YlGnBu colormap, move selected-feature details into its supporting-abstracts section, and add the section divider.

## [2.0.17] - 2026-11-04

- Keep author link arrows inline with their names, matching V4.

## [2.0.16] - 2026-11-04

- Match the V4 masthead layout by placing Publications beneath Authors.

## [2.0.15] - 2026-11-04

- Match the V4 masthead typography rules so the publication reference sits on a separate row below the authors.

## [2.0.14] - 2026-11-04

- Strengthen only the bacterium silhouette outline in the Explorer masthead.

## [2.0.13] - 2026-11-04

- Align the V2 author and publication block to the right edge of the masthead, matching V4.

## [2.0.12] - 2026-11-04

- Add the publication reference to the masthead, increase masthead spacing, and add separators and ordering to the profile sections.

## [2.0.11] - 2026-11-04

- Align the V2 Explorer masthead, coverage summary, feature score panel, and selected-point crosshair with V4.

Pathogen Atlas V2 follows semantic versioning. Release tags use the form
`vMAJOR.MINOR.PATCH`.

## [2.0.10] - 2026-11-03

- Include recorded synonyms in the species search.

## [2.0.9] - 2026-11-03

- Give the main map a responsive fixed height so redraws do not overlap the lower plot.

## [2.0.8] - 2026-11-03

- Match tooltip backgrounds to each point color in both explorer plots.

## [2.0.7] - 2026-11-03

- Restyle the explorer summary as a pathogen coverage header with dataset metrics and a labeled CSV button.

## [2.0.6] - 2026-11-03

- Move the lower plot colorbar label to the left, matching the main map.

## [2.0.5] - 2026-11-03

- Center the lower plot status line and round hover values to three decimal places.

## [2.0.4] - 2026-11-03

- Center the lower plot status line.

## [2.0.3] - 2026-11-03

- Center the lower plot controls and add the spacing used in V4.

## [2.0.2] - 2026-11-03

- Remove the information icon and hover/click hint beneath the species map.

## [2.0.1] - 2026-11-03

- Give the Explorer the large V2 logo and versioned Pathogen Atlas masthead.
- Start semantic release versioning for the V2 project at 2.0.1.
