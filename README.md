# momiji_generator

English | [日本語](README_ja.md)

`momiji_generator` generates image-text interleaved fields from the public [MOMIJI records](https://huggingface.co/datasets/turing-motors/MOMIJI) by retrieving the source web pages available at execution time.

## Overview

The public MOMIJI records identify web documents and images that passed the MOMIJI filtering pipeline. They include source URLs, image placeholders, image URLs, dimensions, and other image metadata, but they do not redistribute the original web-page text or image binaries.

`momiji_generator` reads these records, accesses each source web page, and generates the following fields:

- `text`: the extracted document text with image placeholders
- `text_list`: text segments and image placeholders arranged in document order

This repository is a data-generation utility. It is not the pipeline used to construct and filter the original MOMIJI records. The construction code is available separately in the [MOMIJI repository](https://github.com/turingmotors/MOMIJI).

## Related resources

| Resource | Purpose |
| --- | --- |
| [MOMIJI public records (Huggingface)](https://huggingface.co/datasets/turing-motors/MOMIJI) | Provides the document identifiers, source URLs, image placeholders, image URLs, dimensions, and related metadata for records that passed the final MOMIJI filtering pipeline. |
| [momiji_generator (Github)](https://github.com/turingmotors/momiji_generator) | Retrieves currently available source web pages and generates `text` and `text_list` from the public records. |
| [MOMIJI construction scripts (Github)](https://github.com/turingmotors/MOMIJI) | Provides the AWS implementation used to construct MOMIJI and a local implementation for reproducing the main processing and filtering stages. |

## What this tool does

For each input record, `momiji_generator`:

1. Retrieves the HTML document from the record's `url`.
2. Matches image elements against the URLs listed in `image_info`.
3. Replaces matched image elements with their recorded placeholders and removes unmatched image elements from the HTML used for text extraction.
4. Extracts the main text with [Trafilatura](https://trafilatura.readthedocs.io/).
5. Splits the extracted content into text segments while retaining image placeholders.
6. Writes the generated record to an uncompressed JSONL file.

The tool does **not** download or redistribute image binaries.

## Requirements

- Python 3.12 or later
- Internet access to retrieve the source web pages
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/) for the recommended local workflow, or Docker

## Installation

Clone the repository and install the dependencies with `uv`:

```bash
git clone https://github.com/turingmotors/momiji_generator.git
cd momiji_generator
uv sync
```

`uv sync` creates a project virtual environment and installs the versions recorded in `uv.lock`.

## Input format

The input must be a gzip-compressed JSONL file. Each line must contain one JSON object with the following fields.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `docId` | string | Yes | Document identifier derived from the source Common Crawl record. |
| `url` | string | Yes | Source web-page URL retrieved at execution time. |
| `image_info` | list of objects | Yes | Image metadata associated with the document. |
| `image_info[].url` | string | Yes | Image URL used to match an image element in the retrieved HTML. |
| `image_info[].placeholder` | string | Yes | Placeholder inserted at the corresponding image position. |

An `image_info` object may also contain fields such as image dimensions, EXIF information, and alt text. The tool retains the complete `image_info` list in the output record.

MOMIJI input files can be obtained from the [Hugging Face dataset repository](https://huggingface.co/datasets/turing-motors/MOMIJI).

## Output format

The output is an uncompressed JSONL file. Successfully generated records contain the following top-level fields.

| Field | Type | Description |
| --- | --- | --- |
| `docId` | string | Document identifier copied from the input record. |
| `url` | string | Source web-page URL copied from the input record. |
| `text` | string | Main document text extracted from the web page, including matched image placeholders. |
| `text_list` | list of strings | Text segments and image placeholders in document order. |
| `image_info` | list of objects | Image metadata copied from the input record. |

If a source page cannot be retrieved or its main text cannot be extracted, that record is counted as failed and is not written to the output file.

## Usage with `uv`

Run the generator from the repository root:

```bash
uv run python retrieve_text_from_jsonl.py \
  --input_path 1707947473360.9.jsonl.gz \
  --output_path 1707947473360.9.jsonl \
  --limit 20
```

The command above processes at most 20 records from `1707947473360.9.jsonl.gz` and writes successful results to `1707947473360.9.jsonl`.

### Command-line arguments

| Argument | Required | Description |
| --- | --- | --- |
| `--input_path` | Yes | Path to the gzip-compressed input JSONL file. |
| `--output_path` | Yes | Path to the uncompressed output JSONL file. An existing file at this path is overwritten. |
| `--limit` | No | Maximum number of input records to process. If omitted, all records are processed. |

After processing, the program reports the numbers of successfully generated and failed records.

## Usage with Docker

Build the image from the repository root:

```bash
docker build -t momiji_generator .
```

Run the container while mounting a local data directory:

```bash
docker run --rm \
  -v "$(pwd):/data_io" \
  momiji_generator \
  --input_path /data_io/1707947473360.9.jsonl.gz \
  --output_path /data_io/1707947473360.9.jsonl \
  --limit 20
```

The input and output paths passed to the container must refer to paths inside the mounted directory.

## Reproducibility and limitations

`momiji_generator` accesses the source web pages available when the command is executed. It does not restore a fixed copy of the HTML captured when MOMIJI was originally constructed.

Generated results may therefore differ across executions because a source page may have been:

- updated or removed;
- moved to another URL;
- placed behind authentication or other access restrictions;
- changed in structure, text, or image placement; or
- made temporarily unavailable.

Image URLs may also expire, be replaced, or return different content. Consequently, the generated text, number of images, and document structure may not exactly match the MOMIJI construction-time snapshot or the statistics reported for that snapshot.

To reproduce the extraction and filtering pipeline from Common Crawl WARC files, use the [MOMIJI construction scripts](https://github.com/turingmotors/MOMIJI). Processing the same WARC files can reproduce the text-side pipeline, subject to the documented software environment and settings. Resources retrieved from external image URLs may still differ because those resources can change independently of the WARC files.

Users are responsible for respecting access restrictions, source-site terms, applicable laws, and third-party rights when retrieving and using web content.

## Dataset terms and third-party content

The [MOMIJI dataset card](https://huggingface.co/datasets/turing-motors/MOMIJI) describes the intended uses and conditions for the public MOMIJI records, including use for information analysis under Article 30-4 of the Japanese Copyright Act.

The dataset repository applies [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) to materials for which the dataset publisher holds the necessary rights, such as its dataset card, documentation, and statistics. That license does not grant rights to underlying web-page text, images, alt text, or other third-party content. Rights in such content remain with their respective rights holders.

Before using MOMIJI records or content generated by this tool, review the current dataset card and determine whether the planned use complies with its conditions and all applicable laws. This README does not constitute legal advice.

## License

The software and associated documentation in this repository are released under the [MIT License](LICENSE).

The MIT License applies only to this repository's software and associated documentation. It does not apply to web-page text, images, alt text, metadata, or other third-party content retrieved or processed by the software, and it does not grant permission to use such content.

## Contributing

Bug reports, feature requests, and pull requests are welcome. Please open an issue before proposing a large change so that its scope and design can be discussed.
