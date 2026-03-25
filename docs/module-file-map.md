# Module File Map

This file maps source files to their corresponding modules for code coverage attribution.

<!-- MODULE_FILE_MAP_START -->
app/cbl/COSGN00C.cbl = authentication
app/bms/COSGN00.bms = authentication
app/cpy/CSUSR01Y.cpy = authentication, user-management
app/jcl/DUSRSECJ.jcl = authentication, user-management

app/cbl/COUSR00C.cbl = user-management
app/cbl/COUSR01C.cbl = user-management
app/cbl/COUSR02C.cbl = user-management
app/cbl/COUSR03C.cbl = user-management
app/bms/COUSR00.bms = user-management
app/bms/COUSR01.bms = user-management
app/bms/COUSR02.bms = user-management
app/bms/COUSR03.bms = user-management
app/cbl/COADM01C.cbl = user-management
app/bms/COADM01.bms = user-management

app/cbl/COACTVWC.cbl = account-management
app/cbl/COACTUPC.cbl = account-management
app/bms/COACTVW.bms = account-management
app/bms/COACTUP.bms = account-management
app/cpy/CVACT01Y.cpy = account-management
app/cbl/CBACT01C.cbl = account-management, batch-processing
app/cbl/CBACT02C.cbl = account-management, batch-processing
app/cbl/CBACT03C.cbl = account-management, batch-processing
app/cbl/CBACT04C.cbl = account-management, batch-processing
app/jcl/ACCTFILE.jcl = account-management, batch-processing
app/jcl/INTCALC.jcl = account-management, batch-processing

app/cbl/COCRDLIC.cbl = card-management
app/cbl/COCRDSLC.cbl = card-management
app/cbl/COCRDUPC.cbl = card-management
app/bms/COCRDLI.bms = card-management
app/bms/COCRDSL.bms = card-management
app/bms/COCRDUP.bms = card-management
app/cpy/CVACT02Y.cpy = card-management
app/jcl/CARDFILE.jcl = card-management, batch-processing

app/cbl/COTRN00C.cbl = transaction-management
app/cbl/COTRN01C.cbl = transaction-management
app/cbl/COTRN02C.cbl = transaction-management
app/bms/COTRN00.bms = transaction-management
app/bms/COTRN01.bms = transaction-management
app/bms/COTRN02.bms = transaction-management
app/cpy/CVTRA05Y.cpy = transaction-management
app/cpy/CVTRA06Y.cpy = transaction-management
app/cbl/CBTRN01C.cbl = transaction-management, batch-processing
app/cbl/CBTRN02C.cbl = transaction-management, batch-processing
app/cbl/CBTRN03C.cbl = transaction-management, batch-processing, reporting
app/jcl/TRANFILE.jcl = transaction-management, batch-processing
app/jcl/POSTTRAN.jcl = transaction-management, batch-processing
app/jcl/TRANBKP.jcl = transaction-management, batch-processing
app/jcl/COMBTRAN.jcl = transaction-management, batch-processing
app/jcl/TRANIDX.jcl = transaction-management, batch-processing
app/jcl/TRANREPT.jcl = transaction-management, reporting, batch-processing

app/cbl/COBIL00C.cbl = bill-payment
app/bms/COBIL00.bms = bill-payment

app/cbl/CORPT00C.cbl = reporting
app/bms/CORPT00.bms = reporting
app/cbl/CBSTM03A.cbl = reporting, batch-processing
app/jcl/CREASTMT.jcl = reporting, batch-processing

app/app-authorization-ims-db2-mq/cbl/COPAUA0C.cbl = authorization-processing
app/app-authorization-ims-db2-mq/cbl/COPAUS0C.cbl = authorization-processing
app/app-authorization-ims-db2-mq/cbl/COPAUS1C.cbl = authorization-processing
app/app-authorization-ims-db2-mq/cbl/COPAUS2C.cbl = authorization-processing
app/app-authorization-ims-db2-mq/cbl/CBPAUP0C.cbl = authorization-processing, batch-processing
app/app-authorization-ims-db2-mq/bms/COPAU00.bms = authorization-processing
app/app-authorization-ims-db2-mq/bms/COPAU01.bms = authorization-processing
app/app-authorization-ims-db2-mq/cpy/CIPAUSMY.cpy = authorization-processing
app/app-authorization-ims-db2-mq/cpy/CIPAUDTY.cpy = authorization-processing
app/app-authorization-ims-db2-mq/cpy/CCPAURQY.cpy = authorization-processing
app/app-authorization-ims-db2-mq/cpy/CCPAURLY.cpy = authorization-processing
app/app-authorization-ims-db2-mq/cpy/CCPAUERY.cpy = authorization-processing
app/app-authorization-ims-db2-mq/jcl/CBPAUP0J.jcl = authorization-processing, batch-processing
app/app-authorization-ims-db2-mq/ims/** = authorization-processing
app/app-authorization-ims-db2-mq/ddl/** = authorization-processing
app/app-authorization-ims-db2-mq/dcl/** = authorization-processing

app/app-transaction-type-db2/cbl/COTRTUPC.cbl = transaction-type-management
app/app-transaction-type-db2/cbl/COTRTLIC.cbl = transaction-type-management
app/app-transaction-type-db2/cbl/COBTUPDT.cbl = transaction-type-management, batch-processing
app/app-transaction-type-db2/bms/COTRTUP.bms = transaction-type-management
app/app-transaction-type-db2/bms/COTRTLI.bms = transaction-type-management
app/app-transaction-type-db2/jcl/CREADB21.jcl = transaction-type-management, batch-processing
app/app-transaction-type-db2/jcl/TRANEXTR.jcl = transaction-type-management, batch-processing
app/app-transaction-type-db2/jcl/MNTTRDB2.jcl = transaction-type-management, batch-processing
app/app-transaction-type-db2/ddl/** = transaction-type-management
app/app-transaction-type-db2/dcl/** = transaction-type-management
app/app-transaction-type-db2/ctl/** = transaction-type-management

app/app-vsam-mq/cbl/CODATE01.cbl = mq-integration
app/app-vsam-mq/cbl/COACCT01.cbl = mq-integration

app/cbl/COMEN01C.cbl = authentication
app/bms/COMEN01.bms = authentication
app/cpy/COMEN02Y.cpy = authentication

app/cpy/COCOM01Y.cpy = authentication, account-management, card-management, transaction-management, bill-payment, reporting, authorization-processing, transaction-type-management, mq-integration
app/cpy/CVACT03Y.cpy = account-management, card-management
app/cpy/CVCUS01Y.cpy = account-management
app/cpy/CVTRA01Y.cpy = transaction-management
app/cpy/CVTRA02Y.cpy = transaction-management
app/cpy/CVTRA03Y.cpy = transaction-management
app/cpy/CVTRA04Y.cpy = transaction-management
app/cpy/CVTRA07Y.cpy = transaction-management
app/cpy/COTTL01Y.cpy = authentication, user-management, account-management, card-management, transaction-management
app/cpy/CSDAT01Y.cpy = authentication, user-management, account-management, card-management, transaction-management
app/cpy/CSMSG01Y.cpy = authentication, user-management, account-management, card-management, transaction-management
app/cpy/CSMSG02Y.cpy = authentication, user-management
app/cpy/CSUTLDWY.cpy = data-utilities
app/cpy/CSUTLDPY.cpy = data-utilities
app/cpy/CSSETATY.cpy = data-utilities
app/cpy/CSSTRPFY.cpy = data-utilities
app/cpy/CSLKPCDY.cpy = data-utilities
app/cpy/CODATECN.cpy = data-utilities
app/cpy/CUSTREC.cpy = account-management
app/cpy/UNUSED1Y.cpy = data-utilities

app/cbl/CSUTLDTC.cbl = data-utilities
app/cbl/CBEXPORT.cbl = data-utilities, batch-processing
app/cbl/CBIMPORT.cbl = data-utilities, batch-processing
app/cpy/CVEXPORT.cpy = data-utilities
app/cbl/CBCUS01C.cbl = account-management, batch-processing

app/jcl/CLOSEFIL.jcl = batch-processing
app/jcl/OPENFIL.jcl = batch-processing
app/jcl/CUSTFILE.jcl = batch-processing, account-management
app/jcl/XREFFILE.jcl = batch-processing, account-management, card-management
app/jcl/DEFGDGB.jcl = batch-processing
app/jcl/DEFGDGD.jcl = batch-processing
app/jcl/DISCGRP.jcl = batch-processing, transaction-management
app/jcl/TRANCATG.jcl = batch-processing, transaction-management
app/jcl/TRANTYPE.jcl = batch-processing, transaction-management
app/jcl/TCATBALF.jcl = batch-processing, transaction-management
app/jcl/ESDSRRDS.jcl = batch-processing
app/jcl/WAITSTEP.jcl = batch-processing, data-utilities

app/cbl/COBSWAIT.cbl = data-utilities, batch-processing
app/asm/MVSWAIT.asm = data-utilities, batch-processing
app/asm/COBDATFT.asm = data-utilities

app/csd/** = authentication, user-management, account-management, card-management, transaction-management, bill-payment, reporting, authorization-processing, transaction-type-management, mq-integration
app/data/** = batch-processing
app/proc/** = batch-processing
app/scheduler/** = batch-processing
app/maclib/** = data-utilities
app/catlg/** = batch-processing
<!-- MODULE_FILE_MAP_END -->
