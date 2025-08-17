The `metadata.json` file, located in the `/transcriptions` directory, is the central source of truth for all content in the database. The webapp uses this file to understand and display information about each episode.

Here's a breakdown of the data structure for a single episode entry:

| Field             | Type     | Description                                                                              |
| ----------------- | -------- | ---------------------------------------------------------------------------------------- |
| `id`              | `string` | The unique ID from the source (e.g., YouTube video ID, RSS GUID).                        |
| `source`          | `string` | Where the content came from. Either `"YouTube"` or `"RSS"`.                              |
| `title`           | `string` | The full, original title of the episode or video.                                        |
| `description`     | `string` | The full description from the source.                                                    |
| `duration`        | `number` | The duration of the media in seconds.                                                    |
| `duration_string` | `string` | A human-readable duration string (e.g., "01:23:45").                                     |
| `upload_date`     | `string` | The original upload date in `YYYYMMDD` format.                                           |
| `url`             | `string` | The direct URL to the content's webpage (e.g., the YouTube watch page).                  |
| `thumbnail`       | `string` | A URL to the thumbnail image for the content.                                            |
| `transcript_path` | `string` | The relative path from the project root to the `.txt` transcription file.                |
| `images`          | `array`  | An array of strings, where each string is a relative path to an extracted scene image.   |
| `show`            | `string` | The calculated show name (e.g., "Regulation Podcast", "F**kface Podcast").               |
| `episode_number`  | `number` | The parsed episode number, if one exists in the title. Can be `null`.                      |
| `category`        | `string` | The calculated category of the content (e.g., "Episode", "Sausage Talk", "Gameplay").    |