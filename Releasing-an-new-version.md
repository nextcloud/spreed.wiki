1. Increase the version in `appinfo/info.xml` and commit to stable branch

2. Tag the release:
  ```
  git tag -a v{version} -m "Tagging the {version} release."
  ```

3. Copy the folder and remove development folders:

  ```sh
  rm -rf {packaging}/
  mkdir {packaging}/
  cp -R . {packaging}/spreed/
  rm -rf {packaging}/spreed/l10n/templates/
  rm -rf {packaging}/spreed/l10n/.tx/
  rm -rf {packaging}/spreed/node_modules/
  rm -rf {packaging}/spreed/tests/
  rm -rf {packaging}/spreed/.git/
  rm {packaging}/spreed/l10n/l10n.pl
  rm {packaging}/spreed/CONTRIBUTING.md
  rm {packaging}/spreed/issue_template.md
  rm {packaging}/spreed/README.md
  rm {packaging}/spreed/.gitattributes 
  rm {packaging}/spreed/.gitignore 
  rm {packaging}/spreed/.scrutinizer.yml 
  rm {packaging}/spreed/.travis.yml
  rm {packaging}/spreed/bower.json
  rm {packaging}/spreed/karma.conf.js
  rm {packaging}/spreed/package.json
  rm {packaging}/spreed/run-eslint.sh
  rm {packaging}/spreed/run-stylelint.sh
  rm {packaging}/spreed/.bowerrc
  rm {packaging}/spreed/.drone.yml
  rm {packaging}/spreed/.eslintignore
  rm {packaging}/spreed/.eslintrc.yml
  rm {packaging}/spreed/.gitignore
  rm {packaging}/spreed/.stylelintrc
  ```

4. Sign the app:
  ```
  ../../occ integrity:sign-app --privateKey={keystore}/spreed.key --certificate={keystore}/spreed.crt --path={packaging}/spreed
  ```

5. Zip the folder:
  ```
  cd {packaging}
  zip -r spreed-{version}.zip .
  tar -zcvf spreed-{version}.tar.gz spreed
  cd -
  ```

6. Push the tag and the stable branch:
  ```
  git push origin v{version} master
  ```

7. Add the zip from packaging to the tag.

8. Upload the release to the app store:
  ```
  openssl dgst -sha512 -sign {keystore}/spreed.key {packaging}/spreed-{version}.tar.gz | openssl base64
  ```

9. Announce on twitter :mega: