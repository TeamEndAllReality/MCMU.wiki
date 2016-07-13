The root of the pack JSON has a "key" for the Config URL (it should link to a zip file), named ConfURL, an array of files (named files), and optionally a file removal array, named rmfiles.

An example of a bare bones pack file is
```
{
   "ConfURL": "<URL to pack's config zip>",
   "files": [
      <Json File Download Objects>,
   ],
   "rmfiles": [
      <JSON File Remove Objects>,
   ]
}
```

To continue with the pack formatting and to have the program download files [Here](Pack-JSON-Download-file-format)!