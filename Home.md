# jsonから画像をpng出力

```js
const glob = require("glob");
const fs = require("fs");
const crypto = require('crypto')

/** 画像の出力ディレクトリ。事前に作っておくこと */
const SAVE_ROOT = "./data";

const img = {};

function md5hex(str) {
  const md5 = crypto.createHash('md5')
  return md5.update(str, "base64").digest('hex')
}

glob("*_*.json", function (er, files) {
  for (const file of files) {
    console.log(file);
    const json = JSON.parse(fs.readFileSync(file).toString());

    for (const data of json.data) {
      const imgStr = data.imgb64.replace("data:image/png;base64,", "");
      // マイキャラ名
      const name = data.name.replace(/\?/g, "？").replace(/\!/g, "！");
      const md5 = md5hex(imgStr);

      const key = md5;
      if (!img[key]) {
        const filename = `${SAVE_ROOT}/${md5}.png`;
        fs.writeFileSync(filename, imgStr, "base64");
        img[key] = true;
      }

      if (data.partner && data.partner.imgb64) {
        const imgStr = data.partner.imgb64.replace("data:image/png;base64,", "");
        // マイキャラ名
        const name = data.partner.name.replace(/\?/g, "？");
        const md5 = md5hex(imgStr);

        const key = md5;
        if (img[key]) {
          const filename = `${SAVE_ROOT}/${md5}.png`;
          fs.writeFileSync(filename, imgStr, "base64");
          img[key] = true;
        }
      }
    }
  }
});
```