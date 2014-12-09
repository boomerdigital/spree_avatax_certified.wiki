![](http://cl.ly/VHVj/Avalara_CERTIFIED-150x25-01.png)

# Overview

The Spree Avatax Extenstion was developed by the RailsDog team to integrate Avalara’s Avatax REST API with the Spree e-Commerce solution.  This implementation has been certified by the Avalara team to work with their tax software solution.  The extension was created to work with the basic implementation of a Spree e-Commerce solution, meaning that it will need to be enhanced for more heavily altered or enhanced e-commerce solutions that have been developed.  

## Development Specs
Spree version 2
Rails 4

## Installation
 * Add the following line to your application's Gemfile after the gem 'spree' line: 
`gem 'spree_avatax_certified', :git => 'git://github.com/railsdog/spree_avatax_certified.git'`
 * Install the gem using Bundler: 
`bundle install`
 * Copy & run migrations:
` bundle exec rails g spree_avatax_certified:install`

## Configuration:
An Avatax accoutn/subscription will be needed to and the configure the Avatax settings, Avatax entity use codes, and Tax category codes in the Spree Admin UI.  Please visit the Avalara site first to get an account on their site along with configuring entity use codes and tax category codes.  An Avalara representative will assist in configuring the Avalara web site; which will be used as a data source for configuring the Spree Admin site.

![](http://cl.ly/VB7q/avatax_0.png)

1. In the Spree Admin site configure the Avalara Setting.
![](http://cl.ly/VB1N/avatax_0a.png)

2. Enter the Entity Use Codes that are configured in your Avalara site
![](http://cl.ly/VB4j/avatax_1.png)

3. Configure the Tax category codes that are mirrored in the Avalara site; the description is being passed through the Avalara Rest service.

![](http://cl.ly/VAqK/avatax_3.png)

4. Edit the Shipping Methods configuration settings, to add Tax Use Code for each type of Shipping Method.  The Use code must be matched to a value that is configured in the Avalara site.
![](http://cl.ly/VB92/avatax_4.png)

5. Configure specific users to utilize Customer Code, Avalara Entity Use Code, and Exemption number; Customer Code and Exemption Number are sourced from the Avalara site and the Avalara Entity Use code is a searchable drop down that was previously configured in the system.

![](http://cl.ly/VB0L/avatax_5.png)