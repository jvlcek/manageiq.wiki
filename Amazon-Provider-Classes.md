# Under: app/models/manageiq/providers/

container_manager.rb                                               :class ContainerManager                                                                 < BaseManager
configuration_manager.rb                                           :class ManageIQ::Providers::ConfigurationManager                                        < ::ExtManagementSystem
provisioning_manager.rb                                            :class ManageIQ::Providers::ProvisioningManager                                         < ::ExtManagementSystem

base_manager.rb                                                    :class BaseManager                                                                      < ExtManagementSystem
  base_manager/event_catcher/runner.rb                               :class EventCatcherHandledException                                                   < StandardError
  base_manager/event_catcher/runner.rb                               :class ManageIQ::Providers::BaseManager::EventCatcher::Runner                         < ::MiqWorker::Runner
  base_manager/event_catcher.rb                                      :class ManageIQ::Providers::BaseManager::EventCatcher                                 < MiqWorker
  base_manager/metrics_capture.rb                                    :class ManageIQ::Providers::BaseManager::MetricsCapture
  base_manager/metrics_collector_worker/runner.rb                    :class ManageIQ::Providers::BaseManager::MetricsCollectorWorker::Runner               < ::MiqQueueWorkerBase::Runner
  base_manager/metrics_collector_worker.rb                           :class ManageIQ::Providers::BaseManager::MetricsCollectorWorker                       < MiqQueueWorkerBase
  base_manager/refresh_worker/runner.rb                              :class ManageIQ::Providers::BaseManager::RefreshWorker::Runner                        < ::MiqQueueWorkerBase::Runner
  base_manager/refresh_worker.rb                                     :class ManageIQ::Providers::BaseManager::RefreshWorker                                < MiqQueueWorkerBase

  base_manager/refresher.rb                                          :class BaseManager
  base_manager/refresher.rb                                          :class Refresher

cloud_manager.rb                                                   :class CloudManager                                                                     < BaseManager
cloud_manager.rb                                                   :class                                                                                  << model_name
  cloud_manager/auth_key_pair.rb                                     :class ManageIQ::Providers::CloudManager::AuthKeyPair                                 < ::AuthPrivateKey
  cloud_manager/provision.rb                                         :class ManageIQ::Providers::CloudManager::Provision                                   < MiqProvision
  cloud_manager/provision_workflow.rb                                :class ManageIQ::Providers::CloudManager::ProvisionWorkflow                           < ::MiqProvisionVirtWorkflow
  cloud_manager/refresh_parser.rb                                    :class ManageIQ::Providers::CloudManager::RefreshParser
  cloud_manager/template.rb                                          :class ManageIQ::Providers::CloudManager::Template                                    < ::MiqTemplate
  cloud_manager/vm.rb                                                :class ManageIQ::Providers::CloudManager::Vm                                          < ::Vm

  amazon/cloud_manager.rb                                            :class ManageIQ::Providers::Amazon::CloudManager                                      < ManageIQ::Providers::CloudManager
  amazon/cloud_manager/auth_key_pair.rb                              :class ManageIQ::Providers::Amazon::CloudManager::AuthKeyPair                         < ManageIQ::Providers::CloudManager::AuthKeyPair
  amazon/cloud_manager/availability_zone.rb                          :class ManageIQ::Providers::Amazon::CloudManager::AvailabilityZone                    < ::AvailabilityZone
  amazon/cloud_manager/cloud_volume.rb                               :class ManageIQ::Providers::Amazon::CloudManager::CloudVolume                         < ::CloudVolume
  amazon/cloud_manager/cloud_volume_snapshot.rb                      :class ManageIQ::Providers::Amazon::CloudManager::CloudVolumeSnapshot                 < ::CloudVolumeSnapshot
  amazon/cloud_manager/event_catcher/runner.rb                       :class ManageIQ::Providers::Amazon::CloudManager::EventCatcher::Runner                < ManageIQ::Providers::BaseManager::EventCatcher::Runner
  amazon/cloud_manager/event_catcher/stream.rb                       :class ManageIQ::Providers::Amazon::CloudManager::EventCatcher::Stream
  amazon/cloud_manager/event_catcher.rb                              :class ManageIQ::Providers::Amazon::CloudManager::EventCatcher                        < ManageIQ::Providers::BaseManager::EventCatcher
  amazon/cloud_manager/flavor.rb                                     :class ManageIQ::Providers::Amazon::CloudManager::Flavor                              < ::Flavor
  amazon/cloud_manager/floating_ip.rb                                :class ManageIQ::Providers::Amazon::CloudManager::FloatingIp                          < ::FloatingIp
  amazon/cloud_manager/metrics_capture.rb                            :class ManageIQ::Providers::Amazon::CloudManager::MetricsCapture                      < ManageIQ::Providers::BaseManager::MetricsCapture
  amazon/cloud_manager/metrics_collector_worker/runner.rb            :class ManageIQ::Providers::Amazon::CloudManager::MetricsCollectorWorker::Runner      < ManageIQ::Providers::BaseManager::MetricsCollectorWorker::Runner
  amazon/cloud_manager/metrics_collector_worker.rb                   :class ManageIQ::Providers::Amazon::CloudManager::MetricsCollectorWorker              < ManageIQ::Providers::BaseManager::MetricsCollectorWorker
  amazon/cloud_manager/orchestration_service_option_converter.rb     :class ManageIQ::Providers::Amazon::CloudManager::OrchestrationServiceOptionConverter < ::ServiceOrchestration::OptionConverter
  amazon/cloud_manager/orchestration_stack/status.rb                 :class ManageIQ::Providers::Amazon::CloudManager::OrchestrationStack::Status          < ::OrchestrationStack::Status
  amazon/cloud_manager/orchestration_stack.rb                        :class ManageIQ::Providers::Amazon::CloudManager::OrchestrationStack                  < ::OrchestrationStack
  amazon/cloud_manager/provision.rb                                  :class ManageIQ::Providers::Amazon::CloudManager::Provision                           < ManageIQ::Providers::CloudManager::Provision
  amazon/cloud_manager/provision_workflow.rb                         :class ManageIQ::Providers::Amazon::CloudManager::ProvisionWorkflow                   < ManageIQ::Providers::CloudManager::ProvisionWorkflow
  amazon/cloud_manager/refresh_parser.rb                             :class ManageIQ::Providers::Amazon::CloudManager::RefreshParser                       < ManageIQ::Providers::CloudManager::RefreshParser
  amazon/cloud_manager/refresh_worker/runner.rb                      :class ManageIQ::Providers::Amazon::CloudManager::RefreshWorker::Runner               < ManageIQ::Providers::BaseManager::RefreshWorker::Runner
  amazon/cloud_manager/refresh_worker.rb                             :class ManageIQ::Providers::Amazon::CloudManager::RefreshWorker                       < ManageIQ::Providers::BaseManager::RefreshWorker
  amazon/cloud_manager/refresher.rb                                  :class ManageIQ::Providers::Amazon::CloudManager::Refresher                           < ManageIQ::Providers::BaseManager::Refresher
  amazon/cloud_manager/security_group.rb                             :class ManageIQ::Providers::Amazon::CloudManager::SecurityGroup                       < ::SecurityGroup
  amazon/cloud_manager/template.rb                                   :class ManageIQ::Providers::Amazon::CloudManager::Template                            < ManageIQ::Providers::CloudManager::Template
  amazon/cloud_manager/vm.rb                                         :class ManageIQ::Providers::Amazon::CloudManager::Vm                                  < ManageIQ::Providers::CloudManager::Vm
