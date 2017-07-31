1. Make sure application is set as described in [Hyrax](https://github.com/samvera/hyrax) and [Hyrax management guide](https://github.com/samvera/hyrax/wiki/Hyrax-Management-Guide)    
    - [ ] Production setup
    - [ ] Change background worker from inline to Async ([remove inline option from application.rb](https://github.com/CottageLabs/willow-hyrax/blob/master/config/application.rb#L14-L15))
    - [ ] Workflow definitions     
    - [ ] Browse everything setup (Dropbox, box...)    
    - [ ] Google analytics setup    
    - [ ] Zotero integration    
    - [ ] Add seed data

2. Copy all config options from Willow - Databse, Solr, Fedora ...

3. Locale files for non-english languages
    - Chinese locale file for
        - product_name
        - account_name
        - institution_name
        - institution_name_full 
    - Dataset locale files in all non-english languages

4. Fix gem issue
> The dependency tzinfo-data (>= 0) will be unused by any of the platforms Bundler is installing for. Bundler is installing for ruby but the dependency is only for x86-mingw32, x86-mswin32, x64-mingw32, java. To add those platforms to the bundle, run `bundle lock --add-platform x86-mingw32 x86-mswin32 x64-mingw32 java`.

## Bugs
1. Edit any work page - the left sticky _Save Work_ sidebar needs a margin on top (the top is going under the header).