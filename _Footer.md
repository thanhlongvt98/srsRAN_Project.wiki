# srsRAN Project source code readings
## Source code style
- Factory pattern
## Class derive
* class ngap_impl final : public ngap_interface
* class ngap_interface : public ngap_message_handler,
                         public ngap_event_handler,
                         public ngap_connection_manager,
                         public ngap_nas_message_handler,
                         public ngap_control_message_handler,
                         public ngap_ue_control_manager,
                         public ngap_statistic_interface

## Folder structure
### lib/ngap
* ngap_factory.cpp: define `create_ngap` function as a creational method, actually call ngap_impl creation, return ngap_interface type
* ngap_impl.cpp: define actual implementation of ngap interface
* ngap_context.h: define ngap_context_t
* procedures/: implementation of ngap procedure in 3GPP TS 38.413 version 15.0.0 Release 15
### lib/rrc
### lib/pdcp
### lib/f1ap-cu
### lib/e1ap-cu-cp