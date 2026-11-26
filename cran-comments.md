## Update

This is version 0.2.0 of gtfs2emis, an update of 0.1.2.

### Changes
- `transport_model()` was rewritten for the new interface of {gtfs2gps}, and
  requires {gtfs2gps} >= 3.0-0, which is on CRAN. {gtfstools} (>= 2.0.1) moves
  from Suggests to Imports, and {cli} and {rlang} are new dependencies.
- `transport_model()` and `emission_model()` use at most 2 cores by default
  (`ncores = 2`); `parallel` is deprecated.
- Bug fixes in the emission factors (EMEP/EEA fuel consumption, CETESB), in road
  slope, non-exhaust (wear) emissions and `emis_grid()`. Errors now use {cli}.
- Details are in NEWS.md.

## Test environments

- Local Windows 11 installation (R 4.6.0), with gtfs2gps 3.0-0 and gtfstools 2.0.1
- TODO (maintainer, before submission): GitHub Actions on this version
  (Windows release/oldrel/devel, macOS release/oldrel), win-builder (R-devel)
  and R-hub

## R CMD check results

0 errors | 0 warnings | 1 note

- `checking CRAN incoming feasibility`: <https://cetesb.sp.gov.br/veicular/>
  returns status 202 to automated requests. The page opens in a browser;
  the 202 comes from the site's protection against automated clients.
