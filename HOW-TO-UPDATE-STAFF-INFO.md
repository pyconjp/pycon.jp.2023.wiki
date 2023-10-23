# How to update entry for staff page.

Staff entry is managed by the followings.

- `src/data/staff.json`
- `public/staff/xxxxx.png, jpg, svg..`

## How to add entry

- Add your entry to the following file.
  - `src/data/staff.json`

| key name         | description    | require | memo | 
| -------- | --- | --- |  --- | 
| name     | display name    |  yes   |  |
| icon     | display your image | yes  | input file name for /public/staff/<file name>.|
| division | staff category    |  yes   | staff -> core, day staff -> day|
| twitter | twitter id if you have | no  | https://twitter.com/<entry name> |
| github | github id if you have |  no   | https://github.com/<entry name> |
| facebook | facebook id if you have | no  | https://www.facebook.com/<entry name> | 
| mastdon | mastdon id if you have | no | | 

examale)

```json
    {
        "name": "Akira Inamori",
        "icon": "ainamori_square.png",
        "twitter": "ainamori",
        "github": "ainamori",
        "facebook": "ainamori01",
        "division": "core",
        "mastodon": ""
    },
```

### How to add icon (image)

Upload your image to the following directory.

- `/public/staff/`

## How to fix or delete entry

- Please modify the entry.

