# TODO
- Make symphonia optional

## On Breaking Change
- Make errors `#[non_exhaustive]`

## Known issues
- If the device doesn't support the required sample rate, aliasing may occur
  (this doesn't happen on any normal modern system).
