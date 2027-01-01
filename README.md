# Text Tracks for Video files in TYPO3

When dealing with videos you stream locally (not YouTube etc), you might
want to add text track files (subtitles etc.). This is really important
for accessibility reasons.

Installing this extension does exactly this: You can link to VTT files
with video files when editing the metadata of a video file.

## Installation

    composer req b13/text-tracks

Text Tracks supports TYPO3 v13.4 and v14. The system extension
`filemetadata` needs to be installed, as it provides the metadata fields this
extension adds the text tracks to.

## Usage

Choose any local video in your file list, and you will see that you can
now choose VTT files when editing the video, which is then rendered in the
frontend.

## License

The extension is licensed under GPL v2+, same as the TYPO3 Core. See the LICENSE file.

The extension is highly inspired from https://review.typo3.org/c/Packages/TYPO3.CMS/+/66214 - thanks to Guido Schmechel for the initial work.

## Credits

Text Tracks is maintained by
[b13 GmbH](https://b13.com/?utm_source=readme&utm_medium=referral&utm_campaign=text-tracks), Stuttgart, Germany.

[Find more TYPO3 extensions we have developed](https://b13.com/typo3-extensions?utm_source=readme&utm_medium=referral&utm_campaign=text-tracks)
that help us deliver value in client projects. As part of our work, we focus on
testing and best practices to ensure long-term performance, reliability, and
results in all our code.
