source 'https://github.com/cleveradssolutions/CAS-Specs.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '15.0'

target 'UnityFramework' do
  pod 'CASMediationAppLovin', '13.7.1.0'
  pod 'CASMediationAudienceNetwork', '6.22.1.0'
  pod 'CASMediationBigo', '6.2.0.0'
  pod 'CASMediationCASExchange', '4.9.2.0'
  pod 'CASMediationChartboost', '9.14.2.0'
  pod 'CASMediationGoogleAds', '13.13.0.0'
  pod 'CASMediationInMobi', '11.5.0.1'
  pod 'CASMediationIronSource', '9.8.0.1'
  pod 'CASMediationKidoz', '10.1.5.1'
  pod 'CASMediationLiftoffMonetize', '7.8.0.0'
  pod 'CASMediationMintegral', '8.1.9.0'
  pod 'CASMediationMoloco', '4.13.0.0'
  pod 'CASMediationMonetrix', '1.3.0.1'
  pod 'CASMediationOgury', '5.4.0.0'
  pod 'CASMediationPangle', '8.4.0.9.0'
  pod 'CASMediationUnityAds', '4.22.0.0'
  pod 'CASMediationVerve', '3.9.3.1'
  pod 'CASMediationYangoAds', '8.7.0.1'
  pod 'CASMediationYsoNetwork', '1.2.1.0'
  pod 'CleverAdsSolutions-Base', '4.9.0'
end
target 'Unity-iPhone' do
end
use_frameworks! :linkage => :static

post_install do |installer|
  # CAS Postprocess PodfileFix
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      # Xcode 27 requires iOS 15.0 or newer
      if config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'].to_f < 15.0
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '15.0'
      end
    end
  end
end
