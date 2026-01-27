Get zotero items ID of the collection using zotero-cli & jq

`node bin/zotero-cli.js items --collection G534867G --top | jq -r '[.[] .key] | join(" ")'`

Template `mciro2020.json` to fill data of the conference & papers on zenodo :

```json
{
  "description": "",
  "related_identifiers": [
    {
      "identifier": "zotero://abcd",
      "relation": "isAlternateIdentifier",
      "resource_type": "other",
      "scheme": "url"
    }
  ],
  "communities": [
    {
      "identifier": "micro"
    }
  ],
  "access_right": "open",
  "license": "cc-by-nc-sa-4.0",
  "upload_type": "publication",
  "publication_type": "conferencepaper",
  "notes": "In MICRO 2020, Fate and Impacts of Microplastics: Knowledge and Responsibilities",
  "conference_title": "MICRO 2020, Knowledge and Responsabilities",
  "conference_place": "Online",
  "conference_dates": "23-27 November 2020",
  "conference_url": "https://micro2020.sciencesconf.org/"
}
```

Run these zotzen commands :

```
node zotzen.js IAZCA5BJ 6T8S3HU2 --show --sync
node zotzen.js IAZCA5BJ 6T8S3HU2 --getdoi --template micro2020.json
node zotzen.js IAZCA5BJ 6T8S3HU2 --show --sync
node zotzen.js IAZCA5BJ 6T8S3HU2 --show --pushurl
node zotzen.js IAZCA5BJ 6T8S3HU2 --show --publish
```

Or all in one (seems broken) :

`node zotzen.js IAZCA5BJ 6T8S3HU2 --show --sync --getdoi --template micro2020.json --sync --pushurl --publish`


***

Template `mciro2022.json` to fill data of the conference & papers on zenodo :

```json
{
  "description": "",
  "related_identifiers": [
    {
      "identifier": "zotero://abcd",
      "relation": "isAlternateIdentifier",
      "resource_type": "other",
      "scheme": "url"
    }
  ],
  "communities": [
    {
      "identifier": "micro"
    }
  ],
  "access_right": "open",
  "license": "cc-by-nc-sa-4.0",
  "upload_type": "publication",
  "publication_type": "conferencepaper",
  "notes": "In MICRO 2022, Online Atlas Edition: Plastic Pollution from MACRO to nano",
  "conference_title": "MICRO 2022, Online Atlas Edition: Plastic Pollution from MACRO to nano",
  "conference_place": "Online",
  "conference_dates": "14-18 November 2022",
  "conference_url": "https://micro2022.sciencesconf.org/"
}
```