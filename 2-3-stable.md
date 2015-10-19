Installation
------------
```ruby
gem 'spree_avatax_certified', github: 'railsdog/spree_avatax_certified', branch: '2-3-stable'
```
```shell
bundle install
```
```shell
bundle exec rails g spree_avatax_certified:install
```

If migrations don't copy over, please input: 
```shell
rake railties:install:migrations FROM=spree_avatax_certified
```

Setup
-----

- In the Spree Admin site configure the Avalara Setting.
![avatax_example](https://cloud.githubusercontent.com/assets/6445334/5670974/aedc85ec-9752-11e4-9bf6-23b7433fc7ab.png)


- Enter the Entity Use Codes that are configured in your Avalara site. If you chose to seed the use codes, these will already be set up for you.
![avalara_entity_use_codes](https://cloud.githubusercontent.com/assets/6445334/5671017/f468e2d6-9752-11e4-8e53-efd95feeffb1.png)


- Edit Tax Categories configuration settings. If left blank, the tax code will default to P0000000.
![taxcategories](https://cloud.githubusercontent.com/assets/6445334/5671227/2b840c18-9754-11e4-9f68-99efbfcc9fcd.png)


- Make sure you have your tax rates set up for each tax category you have available on your site. If you use clothing, electronics, and shipping, there should be a tax rate for each of those.
![image](https://cloud.githubusercontent.com/assets/6445334/10485599/0c5d0d72-7259-11e5-888e-d09183f40851.png)
![image](https://cloud.githubusercontent.com/assets/6445334/10485617/218d0f94-7259-11e5-86d4-e1361e023841.png)


- Edit the Shipping Methods configuration settings, to add Tax Category for each type of Shipping Method.
![image](https://cloud.githubusercontent.com/assets/6445334/10485517/a3f929f0-7258-11e5-86a3-e40de4585e4e.png)


- Add Stock Location address. Without this, tax cannot calculate.
![image](https://cloud.githubusercontent.com/assets/6445334/10485464/573cb08c-7258-11e5-8d2f-c3f1a81abd01.png)


- Configure specific users to utilize Avalara Entity Use Code, and Exemption number; Customer Code will be the user's id. Exemption Number are sourced from the Avalara site and the Avalara Entity Use code is a searchable drop down that was previously configured in the system.
![userinfoavalara](https://cloud.githubusercontent.com/assets/6445334/5671095/5e01cdca-9753-11e4-9900-6946c79ad614.png)