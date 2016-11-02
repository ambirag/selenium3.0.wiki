`profile = Selenium::WebDriver::Firefox::Profile.new
 
profile['app.update.auto'] = false

profile['app.update.enabled'] = false

profile['app.update.service.enabled'] = false

profile['app.update.staging.enabled'] = false

profile['app.update.silent'] = false

profile['plugin.state.flash'] = 0

require 'base64'

profile64=Base64.encode64(profile.to_s)

capabilities = Selenium::WebDriver::Remote::Capabilities.firefox(marionette: true, :firefox_options => {'zip' => {profile: profile64}})

Watir::Browser.new(:firefox, :desired_capabilities => capabilities, :http_client => http_client)

This is how you create Selenium WebDriver instances in selenium 3.0. Its working for me, tested this on FFv45 by setting marionette = false , and on FFv49 marionette=true.`