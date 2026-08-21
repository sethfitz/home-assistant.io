## Proposed change

Documents the `fan_level` sensor added to the VeSync integration in
home-assistant/core#PLACEHOLDER.

The fan entity only reports a percentage in `manual` and `normal` modes, so on a purifier left in
`auto` — the usual way to run one — the running speed was not visible anywhere. The new sensor
reports it in every mode. This adds the row to the "Fan & air quality sensors" table.

## Type of change

- [ ] Spelling, grammar or other readability improvements (`current` branch).
- [ ] Adjusted missing or incorrect information in the current documentation (`current` branch).
- [x] Added documentation for a new integration or feature I'm adding to Home Assistant (`next` branch).
- [ ] Added documentation for a breaking change or deprecation (`next` branch).
- [ ] Removed stale or deprecated documentation.

## Additional information

- This PR fixes or closes issue: fixes #
- Link to parent pull request in the codebase: home-assistant/core#PLACEHOLDER
- Link to parent pull request in the Brands repository: 

## Checklist

- [x] I have read and followed the [Documentation Standards](https://developers.home-assistant.io/docs/documenting/standards/).
