# Campfire Go SDK

## Introduction
Campfire's developer APIs offer granular access to Campfire's core accounting,
revenue recognition, and financial data features.

These APIs are designed to be used by developers to build custom integrations,
automate workflows, and perform any other programmatic operations.


## Overview
This SDK is generated from Campfire's OpenAPI specification using the [OpenAPI Generator](https://openapi-generator.tech) project.

- API version: 1.0.0
- Package version: 1.0.0
- Generator version: 7.13.0
- Build package: org.openapitools.codegen.languages.GoClientCodegen

## Installation

```sh
go get github.com/stripedapps/campfire-go-sdk
```

Then import it:

```go
import openapi "github.com/stripedapps/campfire-go-sdk"
```

The generated package name is `openapi`; aliasing it on import (as above) is recommended for readability.

To use a proxy, set the environment variable `HTTP_PROXY`:

```go
os.Setenv("HTTP_PROXY", "http://proxy_name:proxy_port")
```

## Configuration of Server URL

The default server is `https://api.meetcampfire.com`. In most cases you do not need to configure anything.

## Documentation for API Endpoints

All URIs are relative to *https://api.meetcampfire.com*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AccountsPayableAPI* | [**CoaApiV1BillBulkSearchCreate**](docs/AccountsPayableAPI.md#coaapiv1billbulksearchcreate) | **Post** /coa/api/v1/bill/bulk-search | Bulk Search Bills by Number
*AccountsPayableAPI* | [**CoaApiV1BillBulkSyncToRampCreate**](docs/AccountsPayableAPI.md#coaapiv1billbulksynctorampcreate) | **Post** /coa/api/v1/bill/bulk-sync-to-ramp/ | 
*AccountsPayableAPI* | [**CoaApiV1BillCreate**](docs/AccountsPayableAPI.md#coaapiv1billcreate) | **Post** /coa/api/v1/bill/ | Create Accounting Bill
*AccountsPayableAPI* | [**CoaApiV1BillDestroy**](docs/AccountsPayableAPI.md#coaapiv1billdestroy) | **Delete** /coa/api/v1/bill/{id}/ | Delete Accounting Bill
*AccountsPayableAPI* | [**CoaApiV1BillEmptyTransactionDefaultDepartmentTagsRetrieve**](docs/AccountsPayableAPI.md#coaapiv1billemptytransactiondefaultdepartmenttagsretrieve) | **Get** /coa/api/v1/bill/{bill_id}/empty-transaction-default-department-tags | Get Default Department and Tags for Empty Transaction
*AccountsPayableAPI* | [**CoaApiV1BillPartialUpdate**](docs/AccountsPayableAPI.md#coaapiv1billpartialupdate) | **Patch** /coa/api/v1/bill/{id}/ | Partial Update Accounting Bill
*AccountsPayableAPI* | [**CoaApiV1BillPayCreate**](docs/AccountsPayableAPI.md#coaapiv1billpaycreate) | **Post** /coa/api/v1/bill/{bill_id}/pay/ | Mark Bill as Paid
*AccountsPayableAPI* | [**CoaApiV1BillPaymentVoidCreate**](docs/AccountsPayableAPI.md#coaapiv1billpaymentvoidcreate) | **Post** /coa/api/v1/bill/{bill_id}/payment/{payment_id}/void/ | Void Bill Payment
*AccountsPayableAPI* | [**CoaApiV1BillPaymentVoidDestroy**](docs/AccountsPayableAPI.md#coaapiv1billpaymentvoiddestroy) | **Delete** /coa/api/v1/bill/{bill_id}/payment/{payment_id}/void/ | Delete Bill Payment
*AccountsPayableAPI* | [**CoaApiV1BillReopenCreate**](docs/AccountsPayableAPI.md#coaapiv1billreopencreate) | **Post** /coa/api/v1/bill/{bill_id}/reopen/ | Reopen Voided Bill
*AccountsPayableAPI* | [**CoaApiV1BillRetrieve**](docs/AccountsPayableAPI.md#coaapiv1billretrieve) | **Get** /coa/api/v1/bill/ | List Accounting Bills
*AccountsPayableAPI* | [**CoaApiV1BillRetrieve2**](docs/AccountsPayableAPI.md#coaapiv1billretrieve2) | **Get** /coa/api/v1/bill/{id}/ | Retrieve Accounting Bill
*AccountsPayableAPI* | [**CoaApiV1BillSyncToRampCreate**](docs/AccountsPayableAPI.md#coaapiv1billsynctorampcreate) | **Post** /coa/api/v1/bill/{bill_id}/sync-to-ramp/ | Sync Bill to Ramp
*AccountsPayableAPI* | [**CoaApiV1BillUpdate**](docs/AccountsPayableAPI.md#coaapiv1billupdate) | **Put** /coa/api/v1/bill/{id}/ | Update Accounting Bill
*AccountsPayableAPI* | [**CoaApiV1BillVoidCreate**](docs/AccountsPayableAPI.md#coaapiv1billvoidcreate) | **Post** /coa/api/v1/bill/{bill_id}/void/ | Void Bill
*AccountsPayableAPI* | [**CoaApiV1DebitMemoBulkSearchCreate**](docs/AccountsPayableAPI.md#coaapiv1debitmemobulksearchcreate) | **Post** /coa/api/v1/debit-memo/bulk-search | Bulk Search Debit Memos by Number
*AccountsPayableAPI* | [**CoaApiV1DebitMemoCreate**](docs/AccountsPayableAPI.md#coaapiv1debitmemocreate) | **Post** /coa/api/v1/debit-memo | Create Debit Memo
*AccountsPayableAPI* | [**CoaApiV1DebitMemoDestroy**](docs/AccountsPayableAPI.md#coaapiv1debitmemodestroy) | **Delete** /coa/api/v1/debit-memo/{id} | Delete Debit Memo
*AccountsPayableAPI* | [**CoaApiV1DebitMemoList**](docs/AccountsPayableAPI.md#coaapiv1debitmemolist) | **Get** /coa/api/v1/debit-memo | List Debit Memos
*AccountsPayableAPI* | [**CoaApiV1DebitMemoMarkUsedCreate**](docs/AccountsPayableAPI.md#coaapiv1debitmemomarkusedcreate) | **Post** /coa/api/v1/debit-memo/{debit_memo_id}/mark-used | Mark Debit Memo as Used
*AccountsPayableAPI* | [**CoaApiV1DebitMemoNextDebitMemoNumberRetrieve**](docs/AccountsPayableAPI.md#coaapiv1debitmemonextdebitmemonumberretrieve) | **Get** /coa/api/v1/debit-memo/next-debit-memo-number | Get Next Debit Memo Number
*AccountsPayableAPI* | [**CoaApiV1DebitMemoPartialUpdate**](docs/AccountsPayableAPI.md#coaapiv1debitmemopartialupdate) | **Patch** /coa/api/v1/debit-memo/{id} | Partial Update Debit Memo
*AccountsPayableAPI* | [**CoaApiV1DebitMemoPaymentVoidCreate**](docs/AccountsPayableAPI.md#coaapiv1debitmemopaymentvoidcreate) | **Post** /coa/api/v1/debit-memo/{debit_memo_id}/payment/{payment_id}/void | Void Debit Memo Used Payment
*AccountsPayableAPI* | [**CoaApiV1DebitMemoPaymentVoidDestroy**](docs/AccountsPayableAPI.md#coaapiv1debitmemopaymentvoiddestroy) | **Delete** /coa/api/v1/debit-memo/{debit_memo_id}/payment/{payment_id}/void | Delete Debit Memo Used Payment
*AccountsPayableAPI* | [**CoaApiV1DebitMemoReopenCreate**](docs/AccountsPayableAPI.md#coaapiv1debitmemoreopencreate) | **Post** /coa/api/v1/debit-memo/{debit_memo_id}/reopen/ | Reopen Voided Debit Memo
*AccountsPayableAPI* | [**CoaApiV1DebitMemoRetrieve**](docs/AccountsPayableAPI.md#coaapiv1debitmemoretrieve) | **Get** /coa/api/v1/debit-memo/{id} | Retrieve Debit Memo
*AccountsPayableAPI* | [**CoaApiV1DebitMemoUpdate**](docs/AccountsPayableAPI.md#coaapiv1debitmemoupdate) | **Put** /coa/api/v1/debit-memo/{id} | Update Debit Memo
*AccountsPayableAPI* | [**CoaApiV1DebitMemoVoidCreate**](docs/AccountsPayableAPI.md#coaapiv1debitmemovoidcreate) | **Post** /coa/api/v1/debit-memo/{debit_memo_id}/void/ | Void Debit Memo
*AccountsReceivableAPI* | [**BulkCreateInvoices**](docs/AccountsReceivableAPI.md#bulkcreateinvoices) | **Post** /coa/api/v1/invoice/bulk-create | Bulk Create Invoices
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoBulkSearchCreate**](docs/AccountsReceivableAPI.md#coaapiv1creditmemobulksearchcreate) | **Post** /coa/api/v1/credit-memo/bulk-search | Bulk Search Credit Memos by Number
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoCreate**](docs/AccountsReceivableAPI.md#coaapiv1creditmemocreate) | **Post** /coa/api/v1/credit-memo | Create Credit Memo
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoDestroy**](docs/AccountsReceivableAPI.md#coaapiv1creditmemodestroy) | **Delete** /coa/api/v1/credit-memo/{id} | Delete Credit Memo
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoList**](docs/AccountsReceivableAPI.md#coaapiv1creditmemolist) | **Get** /coa/api/v1/credit-memo | List Credit Memos
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoMarkUsedCreate**](docs/AccountsReceivableAPI.md#coaapiv1creditmemomarkusedcreate) | **Post** /coa/api/v1/credit-memo/{credit_memo_id}/mark-used | Mark Credit Memo as Used
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoNextCreditMemoNumberRetrieve**](docs/AccountsReceivableAPI.md#coaapiv1creditmemonextcreditmemonumberretrieve) | **Get** /coa/api/v1/credit-memo/next-credit-memo-number | Get Next Credit Memo Number
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoPartialUpdate**](docs/AccountsReceivableAPI.md#coaapiv1creditmemopartialupdate) | **Patch** /coa/api/v1/credit-memo/{id} | Partial Update Credit Memo
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoPaymentVoidCreate**](docs/AccountsReceivableAPI.md#coaapiv1creditmemopaymentvoidcreate) | **Post** /coa/api/v1/credit-memo/{credit_memo_id}/payment/{payment_id}/void | Void Credit Memo Used Payment
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoPaymentVoidDestroy**](docs/AccountsReceivableAPI.md#coaapiv1creditmemopaymentvoiddestroy) | **Delete** /coa/api/v1/credit-memo/{credit_memo_id}/payment/{payment_id}/void | Delete Credit Memo Used Payment
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoReopenCreate**](docs/AccountsReceivableAPI.md#coaapiv1creditmemoreopencreate) | **Post** /coa/api/v1/credit-memo/{credit_memo_id}/reopen/ | Reopen Voided Credit Memo
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoRetrieve**](docs/AccountsReceivableAPI.md#coaapiv1creditmemoretrieve) | **Get** /coa/api/v1/credit-memo/{id} | Retrieve Credit Memo
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoUpdate**](docs/AccountsReceivableAPI.md#coaapiv1creditmemoupdate) | **Put** /coa/api/v1/credit-memo/{id} | Update Credit Memo
*AccountsReceivableAPI* | [**CoaApiV1CreditMemoVoidCreate**](docs/AccountsReceivableAPI.md#coaapiv1creditmemovoidcreate) | **Post** /coa/api/v1/credit-memo/{credit_memo_id}/void/ | Void Credit Memo
*AccountsReceivableAPI* | [**CoaApiV1InvoiceBulkApplyPaymentCreate**](docs/AccountsReceivableAPI.md#coaapiv1invoicebulkapplypaymentcreate) | **Post** /coa/api/v1/invoice/bulk-apply-payment | Bulk Apply Transaction Payment to Selected Invoices
*AccountsReceivableAPI* | [**CoaApiV1InvoiceBulkSearchCreate**](docs/AccountsReceivableAPI.md#coaapiv1invoicebulksearchcreate) | **Post** /coa/api/v1/invoice/bulk-search | Bulk Search Invoices by Number
*AccountsReceivableAPI* | [**CoaApiV1InvoiceCalculatePaymentCreate**](docs/AccountsReceivableAPI.md#coaapiv1invoicecalculatepaymentcreate) | **Post** /coa/api/v1/invoice/{invoice_id}/calculate-payment | Calculate Invoice Payment
*AccountsReceivableAPI* | [**CoaApiV1InvoiceCreate**](docs/AccountsReceivableAPI.md#coaapiv1invoicecreate) | **Post** /coa/api/v1/invoice/ | Create Invoice
*AccountsReceivableAPI* | [**CoaApiV1InvoiceDefaultPaymentCreate**](docs/AccountsReceivableAPI.md#coaapiv1invoicedefaultpaymentcreate) | **Post** /coa/api/v1/invoice/{invoice_id}/default-payment | Get Default Payment Amount
*AccountsReceivableAPI* | [**CoaApiV1InvoiceDestroy**](docs/AccountsReceivableAPI.md#coaapiv1invoicedestroy) | **Delete** /coa/api/v1/invoice/{id}/ | Delete Invoice
*AccountsReceivableAPI* | [**CoaApiV1InvoiceList**](docs/AccountsReceivableAPI.md#coaapiv1invoicelist) | **Get** /coa/api/v1/invoice/ | List Invoices
*AccountsReceivableAPI* | [**CoaApiV1InvoicePartialUpdate**](docs/AccountsReceivableAPI.md#coaapiv1invoicepartialupdate) | **Patch** /coa/api/v1/invoice/{id}/ | Partial Update Invoice
*AccountsReceivableAPI* | [**CoaApiV1InvoicePayCreate**](docs/AccountsReceivableAPI.md#coaapiv1invoicepaycreate) | **Post** /coa/api/v1/invoice/{invoice_id}/pay/ | Mark Invoice as Paid
*AccountsReceivableAPI* | [**CoaApiV1InvoicePaymentVoidCreate**](docs/AccountsReceivableAPI.md#coaapiv1invoicepaymentvoidcreate) | **Post** /coa/api/v1/invoice/{invoice_id}/payment/{payment_id}/void/ | Void Invoice Payment
*AccountsReceivableAPI* | [**CoaApiV1InvoicePaymentVoidDestroy**](docs/AccountsReceivableAPI.md#coaapiv1invoicepaymentvoiddestroy) | **Delete** /coa/api/v1/invoice/{invoice_id}/payment/{payment_id}/void/ | Delete Invoice Payment
*AccountsReceivableAPI* | [**CoaApiV1InvoiceReopenCreate**](docs/AccountsReceivableAPI.md#coaapiv1invoicereopencreate) | **Post** /coa/api/v1/invoice/{invoice_id}/reopen/ | Reopen Voided Invoice
*AccountsReceivableAPI* | [**CoaApiV1InvoiceReportDataRetrieve**](docs/AccountsReceivableAPI.md#coaapiv1invoicereportdataretrieve) | **Get** /coa/api/v1/invoice/report/{id}/data | Execute invoice report
*AccountsReceivableAPI* | [**CoaApiV1InvoiceReportPreviewRetrieve**](docs/AccountsReceivableAPI.md#coaapiv1invoicereportpreviewretrieve) | **Get** /coa/api/v1/invoice/report/preview | Preview invoice report
*AccountsReceivableAPI* | [**CoaApiV1InvoiceRetrieve**](docs/AccountsReceivableAPI.md#coaapiv1invoiceretrieve) | **Get** /coa/api/v1/invoice/{id}/ | Retrieve Invoice
*AccountsReceivableAPI* | [**CoaApiV1InvoiceUpdate**](docs/AccountsReceivableAPI.md#coaapiv1invoiceupdate) | **Put** /coa/api/v1/invoice/{id}/ | Update Invoice
*AccountsReceivableAPI* | [**CoaApiV1InvoiceVoidCreate**](docs/AccountsReceivableAPI.md#coaapiv1invoicevoidcreate) | **Post** /coa/api/v1/invoice/{invoice_id}/void/ | Void Invoice
*BankReconciliationAPI* | [**CoaApiV2ReconciliationBulkMatchTransactionsCreate**](docs/BankReconciliationAPI.md#coaapiv2reconciliationbulkmatchtransactionscreate) | **Post** /coa/api/v2/reconciliation/{id}/bulk-match-transactions | Bulk Match GL Transactions to Statement Transactions
*BankReconciliationAPI* | [**CoaApiV2ReconciliationCreate**](docs/BankReconciliationAPI.md#coaapiv2reconciliationcreate) | **Post** /coa/api/v2/reconciliation | Create Bank Reconciliation Report
*BankReconciliationAPI* | [**CoaApiV2ReconciliationDestroy**](docs/BankReconciliationAPI.md#coaapiv2reconciliationdestroy) | **Delete** /coa/api/v2/reconciliation/{id} | Delete Bank Reconciliation Report
*BankReconciliationAPI* | [**CoaApiV2ReconciliationList**](docs/BankReconciliationAPI.md#coaapiv2reconciliationlist) | **Get** /coa/api/v2/reconciliation | List Bank Reconciliation Reports
*BankReconciliationAPI* | [**CoaApiV2ReconciliationPartialUpdate**](docs/BankReconciliationAPI.md#coaapiv2reconciliationpartialupdate) | **Patch** /coa/api/v2/reconciliation/{id} | Partial Update Bank Reconciliation Report
*BankReconciliationAPI* | [**CoaApiV2ReconciliationRetrieve**](docs/BankReconciliationAPI.md#coaapiv2reconciliationretrieve) | **Get** /coa/api/v2/reconciliation/{id} | Get Bank Reconciliation Report
*BankReconciliationAPI* | [**CoaApiV2ReconciliationSourceTransactionsList**](docs/BankReconciliationAPI.md#coaapiv2reconciliationsourcetransactionslist) | **Get** /coa/api/v2/reconciliation/{id}/source-transactions | List GL Transactions for Reconciliation
*BankReconciliationAPI* | [**CoaApiV2ReconciliationTransactionsConfirmCreate**](docs/BankReconciliationAPI.md#coaapiv2reconciliationtransactionsconfirmcreate) | **Post** /coa/api/v2/reconciliation/{id}/transactions/confirm | Confirm Selection of Transactions to Reconcile
*BankReconciliationAPI* | [**CoaApiV2ReconciliationUpdate**](docs/BankReconciliationAPI.md#coaapiv2reconciliationupdate) | **Put** /coa/api/v2/reconciliation/{id} | Update Bank Reconciliation Report
*CaAPI* | [**CaApiFileTempDownloadUrlRetrieve**](docs/CaAPI.md#caapifiletempdownloadurlretrieve) | **Get** /ca/api/file/{id}/temp-download-url | 
*CashManagementAPI* | [**CaApiAccountDestroy**](docs/CashManagementAPI.md#caapiaccountdestroy) | **Delete** /ca/api/account/{id} | Delete Bank Account
*CashManagementAPI* | [**CaApiAccountPartialUpdate**](docs/CashManagementAPI.md#caapiaccountpartialupdate) | **Patch** /ca/api/account/{id} | Partial Update Bank Account
*CashManagementAPI* | [**CaApiAccountRetrieve**](docs/CashManagementAPI.md#caapiaccountretrieve) | **Get** /ca/api/account/{id} | Retrieve Bank Account
*CashManagementAPI* | [**CaApiAccountUpdate**](docs/CashManagementAPI.md#caapiaccountupdate) | **Put** /ca/api/account/{id} | Update Bank Account
*CashManagementAPI* | [**CaApiBankFeedCreate**](docs/CashManagementAPI.md#caapibankfeedcreate) | **Post** /ca/api/bank-feed/{account_id} | Post Bank Feed
*CashManagementAPI* | [**CaApiTransactionDestroy**](docs/CashManagementAPI.md#caapitransactiondestroy) | **Delete** /ca/api/transaction/{id} | Delete Bank Transaction
*CashManagementAPI* | [**CaApiTransactionPartialUpdate**](docs/CashManagementAPI.md#caapitransactionpartialupdate) | **Patch** /ca/api/transaction/{id} | Partial Update Bank Transaction
*CashManagementAPI* | [**CaApiTransactionRetrieve**](docs/CashManagementAPI.md#caapitransactionretrieve) | **Get** /ca/api/transaction/{id} | Retrieve Bank Transaction
*CashManagementAPI* | [**CaApiTransactionUpdate**](docs/CashManagementAPI.md#caapitransactionupdate) | **Put** /ca/api/transaction/{id} | Update Bank Transaction
*CashManagementAPI* | [**CreateAccount**](docs/CashManagementAPI.md#createaccount) | **Post** /ca/api/account | Create Bank Account
*CashManagementAPI* | [**CreateBankTransaction**](docs/CashManagementAPI.md#createbanktransaction) | **Post** /ca/api/transaction | Create Bank Transaction
*CashManagementAPI* | [**ListAccounts**](docs/CashManagementAPI.md#listaccounts) | **Get** /ca/api/account | List Bank Accounts
*CashManagementAPI* | [**ListBankTransactions**](docs/CashManagementAPI.md#listbanktransactions) | **Get** /ca/api/transaction | List Bank Transactions
*CoaAPI* | [**CoaApiEntityAttachmentCreate**](docs/CoaAPI.md#coaapientityattachmentcreate) | **Post** /coa/api/entity/{entity_id}/attachment | Upload Entity Invoice Email Attachment
*CoaAPI* | [**CoaApiFixedAssetAutomationAccountsRetrieve**](docs/CoaAPI.md#coaapifixedassetautomationaccountsretrieve) | **Get** /coa/api/fixed-asset-automation/accounts | 
*CoaAPI* | [**CoaApiFixedAssetAutomationAssetClassesRetrieve**](docs/CoaAPI.md#coaapifixedassetautomationassetclassesretrieve) | **Get** /coa/api/fixed-asset-automation/asset-classes | 
*CoaAPI* | [**CoaApiFixedAssetAutomationCreate**](docs/CoaAPI.md#coaapifixedassetautomationcreate) | **Post** /coa/api/fixed-asset-automation/ | 
*CoaAPI* | [**CoaApiFixedAssetAutomationDestroy**](docs/CoaAPI.md#coaapifixedassetautomationdestroy) | **Delete** /coa/api/fixed-asset-automation/{id}/ | 
*CoaAPI* | [**CoaApiFixedAssetAutomationList**](docs/CoaAPI.md#coaapifixedassetautomationlist) | **Get** /coa/api/fixed-asset-automation/ | 
*CoaAPI* | [**CoaApiFixedAssetAutomationMatchPartialUpdate**](docs/CoaAPI.md#coaapifixedassetautomationmatchpartialupdate) | **Patch** /coa/api/fixed-asset-automation-match/{id}/ | 
*CoaAPI* | [**CoaApiFixedAssetAutomationMatchRetrieve**](docs/CoaAPI.md#coaapifixedassetautomationmatchretrieve) | **Get** /coa/api/fixed-asset-automation-match/{id}/ | 
*CoaAPI* | [**CoaApiFixedAssetAutomationMatchUpdate**](docs/CoaAPI.md#coaapifixedassetautomationmatchupdate) | **Put** /coa/api/fixed-asset-automation-match/{id}/ | 
*CoaAPI* | [**CoaApiFixedAssetAutomationMatchesList**](docs/CoaAPI.md#coaapifixedassetautomationmatcheslist) | **Get** /coa/api/fixed-asset-automation/matches | 
*CoaAPI* | [**CoaApiFixedAssetAutomationPartialUpdate**](docs/CoaAPI.md#coaapifixedassetautomationpartialupdate) | **Patch** /coa/api/fixed-asset-automation/{id}/ | 
*CoaAPI* | [**CoaApiFixedAssetAutomationRetrieve**](docs/CoaAPI.md#coaapifixedassetautomationretrieve) | **Get** /coa/api/fixed-asset-automation/{id}/ | 
*CoaAPI* | [**CoaApiFixedAssetAutomationRunCreate**](docs/CoaAPI.md#coaapifixedassetautomationruncreate) | **Post** /coa/api/fixed-asset-automation/run | 
*CoaAPI* | [**CoaApiFixedAssetAutomationUpdate**](docs/CoaAPI.md#coaapifixedassetautomationupdate) | **Put** /coa/api/fixed-asset-automation/{id}/ | 
*CoaAPI* | [**CoaApiFixedAssetReconciliationUnmatchedGlRetrieve**](docs/CoaAPI.md#coaapifixedassetreconciliationunmatchedglretrieve) | **Get** /coa/api/fixed-asset/reconciliation/unmatched-gl | 
*CoaAPI* | [**CoaApiTransactionBulkUpdateCreate**](docs/CoaAPI.md#coaapitransactionbulkupdatecreate) | **Post** /coa/api/transaction/bulk-update | 
*CoaAPI* | [**CoaApiTransactionMatchProcessCreate**](docs/CoaAPI.md#coaapitransactionmatchprocesscreate) | **Post** /coa/api/transaction-match-process | 
*CoaAPI* | [**CoaApiTransactionMatchesCountRetrieve**](docs/CoaAPI.md#coaapitransactionmatchescountretrieve) | **Get** /coa/api/transaction-matches-count | 
*CoaAPI* | [**CoaApiTransactionMatchesDestroy**](docs/CoaAPI.md#coaapitransactionmatchesdestroy) | **Delete** /coa/api/transaction-matches/{id} | 
*CoaAPI* | [**CoaApiTransactionMatchesList**](docs/CoaAPI.md#coaapitransactionmatcheslist) | **Get** /coa/api/transaction-matches | 
*CoaAPI* | [**CoaApiTransactionMatchesPartialUpdate**](docs/CoaAPI.md#coaapitransactionmatchespartialupdate) | **Patch** /coa/api/transaction-matches/{id} | 
*CoaAPI* | [**CoaApiTransactionMatchesRejectCreate**](docs/CoaAPI.md#coaapitransactionmatchesrejectcreate) | **Post** /coa/api/transaction-matches/{id}/reject | 
*CoaAPI* | [**CoaApiTransactionMatchesRetrieve**](docs/CoaAPI.md#coaapitransactionmatchesretrieve) | **Get** /coa/api/transaction-matches/{id} | 
*CoaAPI* | [**CoaApiTransactionMatchesStatusCreate**](docs/CoaAPI.md#coaapitransactionmatchesstatuscreate) | **Post** /coa/api/transaction-matches/{id}/status | 
*CoaAPI* | [**CoaApiTransactionMatchesStatusUpdate**](docs/CoaAPI.md#coaapitransactionmatchesstatusupdate) | **Put** /coa/api/transaction-matches/{id}/status | 
*CoaAPI* | [**CoaApiTransactionMatchesUpdate**](docs/CoaAPI.md#coaapitransactionmatchesupdate) | **Put** /coa/api/transaction-matches/{id} | 
*CoaAPI* | [**CoaApiTransactionMergeCreate**](docs/CoaAPI.md#coaapitransactionmergecreate) | **Post** /coa/api/transaction/merge | Merge Chart Transactions
*CoaAPI* | [**CoaApiTransactionMergeRetrieve**](docs/CoaAPI.md#coaapitransactionmergeretrieve) | **Get** /coa/api/transaction/merge | Preview Chart Transaction Merge
*CoaAPI* | [**CoaApiV1BillAmortizationCreate**](docs/CoaAPI.md#coaapiv1billamortizationcreate) | **Post** /coa/api/v1/bill/amortization | 
*CoaAPI* | [**CoaApiV1BillAmortizationCreate2**](docs/CoaAPI.md#coaapiv1billamortizationcreate2) | **Post** /coa/api/v1/bill/{bill_id}/amortization | 
*CoaAPI* | [**CoaApiV1BillAmortizationDestroy**](docs/CoaAPI.md#coaapiv1billamortizationdestroy) | **Delete** /coa/api/v1/bill/amortization | 
*CoaAPI* | [**CoaApiV1BillAmortizationDestroy2**](docs/CoaAPI.md#coaapiv1billamortizationdestroy2) | **Delete** /coa/api/v1/bill/{bill_id}/amortization | 
*CoaAPI* | [**CoaApiV1BillAmortizationGenerateScheduleRetrieve**](docs/CoaAPI.md#coaapiv1billamortizationgeneratescheduleretrieve) | **Get** /coa/api/v1/bill/amortization/generate-schedule | 
*CoaAPI* | [**CoaApiV1BillAmortizationGenerateScheduleUpdate**](docs/CoaAPI.md#coaapiv1billamortizationgeneratescheduleupdate) | **Put** /coa/api/v1/bill/amortization/generate-schedule | 
*CoaAPI* | [**CoaApiV1BillAmortizationRetrieve**](docs/CoaAPI.md#coaapiv1billamortizationretrieve) | **Get** /coa/api/v1/bill/amortization | 
*CoaAPI* | [**CoaApiV1BillAmortizationRetrieve2**](docs/CoaAPI.md#coaapiv1billamortizationretrieve2) | **Get** /coa/api/v1/bill/{bill_id}/amortization | 
*CoaAPI* | [**CoaApiV1CreditMemoPdfRetrieve**](docs/CoaAPI.md#coaapiv1creditmemopdfretrieve) | **Get** /coa/api/v1/credit-memo/{id}/pdf/ | 
*CoaAPI* | [**CoaApiV1CreditMemoSendUpdate**](docs/CoaAPI.md#coaapiv1creditmemosendupdate) | **Put** /coa/api/v1/credit-memo/{id}/send/ | 
*CoaAPI* | [**CoaApiV1InvoiceStatementClientPdfRetrieve**](docs/CoaAPI.md#coaapiv1invoicestatementclientpdfretrieve) | **Get** /coa/api/v1/invoice/statement/client/{client_id}/pdf/ | 
*CoaAPI* | [**CoaApiV2ReconciliationParseStatementPageCreate**](docs/CoaAPI.md#coaapiv2reconciliationparsestatementpagecreate) | **Post** /coa/api/v2/reconciliation/parse-statement-page | 
*CoaAPI* | [**CoaApiVendorCustomField1Create**](docs/CoaAPI.md#coaapivendorcustomfield1create) | **Post** /coa/api/vendor_custom_field_1/ | 
*CoaAPI* | [**CoaApiVendorCustomField1Destroy**](docs/CoaAPI.md#coaapivendorcustomfield1destroy) | **Delete** /coa/api/vendor_custom_field_1/{id}/ | 
*CoaAPI* | [**CoaApiVendorCustomField1List**](docs/CoaAPI.md#coaapivendorcustomfield1list) | **Get** /coa/api/vendor_custom_field_1/ | 
*CoaAPI* | [**CoaApiVendorCustomField1PartialUpdate**](docs/CoaAPI.md#coaapivendorcustomfield1partialupdate) | **Patch** /coa/api/vendor_custom_field_1/{id}/ | 
*CoaAPI* | [**CoaApiVendorCustomField1Retrieve**](docs/CoaAPI.md#coaapivendorcustomfield1retrieve) | **Get** /coa/api/vendor_custom_field_1/{id}/ | 
*CoaAPI* | [**CoaApiVendorCustomField1Update**](docs/CoaAPI.md#coaapivendorcustomfield1update) | **Put** /coa/api/vendor_custom_field_1/{id}/ | 
*CoaAPI* | [**CoaApiVendorSummaryList**](docs/CoaAPI.md#coaapivendorsummarylist) | **Get** /coa/api/vendor/summary | 
*CompanyObjectsAPI* | [**CaApiV1CustomFieldsCreate**](docs/CompanyObjectsAPI.md#caapiv1customfieldscreate) | **Post** /ca/api/v1/custom-fields | Create Custom Field
*CompanyObjectsAPI* | [**CaApiV1CustomFieldsDestroy**](docs/CompanyObjectsAPI.md#caapiv1customfieldsdestroy) | **Delete** /ca/api/v1/custom-fields/{id} | Delete Custom Field
*CompanyObjectsAPI* | [**CaApiV1CustomFieldsList**](docs/CompanyObjectsAPI.md#caapiv1customfieldslist) | **Get** /ca/api/v1/custom-fields | List Custom Fields
*CompanyObjectsAPI* | [**CaApiV1CustomFieldsPartialUpdate**](docs/CompanyObjectsAPI.md#caapiv1customfieldspartialupdate) | **Patch** /ca/api/v1/custom-fields/{id} | Partial Update Custom Field
*CompanyObjectsAPI* | [**CaApiV1CustomFieldsRetrieve**](docs/CompanyObjectsAPI.md#caapiv1customfieldsretrieve) | **Get** /ca/api/v1/custom-fields/{id} | Retrieve Custom Field
*CompanyObjectsAPI* | [**CaApiV1CustomFieldsUpdate**](docs/CompanyObjectsAPI.md#caapiv1customfieldsupdate) | **Put** /ca/api/v1/custom-fields/{id} | Update Custom Field
*CompanyObjectsAPI* | [**CoaApiAccountBalanceSheetCreate**](docs/CompanyObjectsAPI.md#coaapiaccountbalancesheetcreate) | **Post** /coa/api/account/balance-sheet | Create Chart Account
*CompanyObjectsAPI* | [**CoaApiAccountBalanceSheetList**](docs/CompanyObjectsAPI.md#coaapiaccountbalancesheetlist) | **Get** /coa/api/account/balance-sheet | List Chart Accounts
*CompanyObjectsAPI* | [**CoaApiAccountCreate**](docs/CompanyObjectsAPI.md#coaapiaccountcreate) | **Post** /coa/api/account | Create Chart Account
*CompanyObjectsAPI* | [**CoaApiAccountDestroy**](docs/CompanyObjectsAPI.md#coaapiaccountdestroy) | **Delete** /coa/api/account/{id} | Delete Chart Account
*CompanyObjectsAPI* | [**CoaApiAccountIncomeStatementCreate**](docs/CompanyObjectsAPI.md#coaapiaccountincomestatementcreate) | **Post** /coa/api/account/income-statement | Create Chart Account
*CompanyObjectsAPI* | [**CoaApiAccountIncomeStatementList**](docs/CompanyObjectsAPI.md#coaapiaccountincomestatementlist) | **Get** /coa/api/account/income-statement | 
*CompanyObjectsAPI* | [**CoaApiAccountList**](docs/CompanyObjectsAPI.md#coaapiaccountlist) | **Get** /coa/api/account | 
*CompanyObjectsAPI* | [**CoaApiAccountPartialUpdate**](docs/CompanyObjectsAPI.md#coaapiaccountpartialupdate) | **Patch** /coa/api/account/{id} | Partial Update Chart Account
*CompanyObjectsAPI* | [**CoaApiAccountRetrieve**](docs/CompanyObjectsAPI.md#coaapiaccountretrieve) | **Get** /coa/api/account/{id} | Retrieve Chart Account
*CompanyObjectsAPI* | [**CoaApiAccountUpdate**](docs/CompanyObjectsAPI.md#coaapiaccountupdate) | **Put** /coa/api/account/{id} | Update Chart Account
*CompanyObjectsAPI* | [**CoaApiCostAllocationsCreate**](docs/CompanyObjectsAPI.md#coaapicostallocationscreate) | **Post** /coa/api/cost-allocations | Create Cost Allocation
*CompanyObjectsAPI* | [**CoaApiCostAllocationsDestroy**](docs/CompanyObjectsAPI.md#coaapicostallocationsdestroy) | **Delete** /coa/api/cost-allocations/{id} | Delete Cost Allocation
*CompanyObjectsAPI* | [**CoaApiCostAllocationsList**](docs/CompanyObjectsAPI.md#coaapicostallocationslist) | **Get** /coa/api/cost-allocations | List Cost Allocation
*CompanyObjectsAPI* | [**CoaApiCostAllocationsPartialUpdate**](docs/CompanyObjectsAPI.md#coaapicostallocationspartialupdate) | **Patch** /coa/api/cost-allocations/{id} | Partial Update Cost Allocation
*CompanyObjectsAPI* | [**CoaApiCostAllocationsRetrieve**](docs/CompanyObjectsAPI.md#coaapicostallocationsretrieve) | **Get** /coa/api/cost-allocations/{id} | Get Cost Allocation
*CompanyObjectsAPI* | [**CoaApiCostAllocationsUpdate**](docs/CompanyObjectsAPI.md#coaapicostallocationsupdate) | **Put** /coa/api/cost-allocations/{id} | Update Cost Allocation
*CompanyObjectsAPI* | [**CoaApiDepartmentCreate**](docs/CompanyObjectsAPI.md#coaapidepartmentcreate) | **Post** /coa/api/department | Create Department
*CompanyObjectsAPI* | [**CoaApiDepartmentDestroy**](docs/CompanyObjectsAPI.md#coaapidepartmentdestroy) | **Delete** /coa/api/department/{id} | Delete Department
*CompanyObjectsAPI* | [**CoaApiDepartmentList**](docs/CompanyObjectsAPI.md#coaapidepartmentlist) | **Get** /coa/api/department | List Departments
*CompanyObjectsAPI* | [**CoaApiDepartmentPartialUpdate**](docs/CompanyObjectsAPI.md#coaapidepartmentpartialupdate) | **Patch** /coa/api/department/{id} | Partial Update Department
*CompanyObjectsAPI* | [**CoaApiDepartmentRetrieve**](docs/CompanyObjectsAPI.md#coaapidepartmentretrieve) | **Get** /coa/api/department/{id} | Retrieve Department
*CompanyObjectsAPI* | [**CoaApiDepartmentUpdate**](docs/CompanyObjectsAPI.md#coaapidepartmentupdate) | **Put** /coa/api/department/{id} | Update Department
*CompanyObjectsAPI* | [**CoaApiFixedAssetClassCreate**](docs/CompanyObjectsAPI.md#coaapifixedassetclasscreate) | **Post** /coa/api/fixed-asset-class | Create Fixed Asset Class
*CompanyObjectsAPI* | [**CoaApiFixedAssetClassDestroy**](docs/CompanyObjectsAPI.md#coaapifixedassetclassdestroy) | **Delete** /coa/api/fixed-asset-class/{id} | Delete Fixed Asset Class
*CompanyObjectsAPI* | [**CoaApiFixedAssetClassList**](docs/CompanyObjectsAPI.md#coaapifixedassetclasslist) | **Get** /coa/api/fixed-asset-class | List Fixed Asset Classes
*CompanyObjectsAPI* | [**CoaApiFixedAssetClassPartialUpdate**](docs/CompanyObjectsAPI.md#coaapifixedassetclasspartialupdate) | **Patch** /coa/api/fixed-asset-class/{id} | Partial Fixed Asset Class
*CompanyObjectsAPI* | [**CoaApiFixedAssetClassRetrieve**](docs/CompanyObjectsAPI.md#coaapifixedassetclassretrieve) | **Get** /coa/api/fixed-asset-class/{id} | Retrieve Fixed Asset Class
*CompanyObjectsAPI* | [**CoaApiFixedAssetClassUpdate**](docs/CompanyObjectsAPI.md#coaapifixedassetclassupdate) | **Put** /coa/api/fixed-asset-class/{id} | Update Fixed Asset Class
*CompanyObjectsAPI* | [**CoaApiTagCreate**](docs/CompanyObjectsAPI.md#coaapitagcreate) | **Post** /coa/api/tag | Create Custom Dimension
*CompanyObjectsAPI* | [**CoaApiTagDestroy**](docs/CompanyObjectsAPI.md#coaapitagdestroy) | **Delete** /coa/api/tag/{id} | Delete Custom Dimension
*CompanyObjectsAPI* | [**CoaApiTagGroupCreate**](docs/CompanyObjectsAPI.md#coaapitaggroupcreate) | **Post** /coa/api/tag-group | Create Custom Dimension Group
*CompanyObjectsAPI* | [**CoaApiTagGroupDestroy**](docs/CompanyObjectsAPI.md#coaapitaggroupdestroy) | **Delete** /coa/api/tag-group/{id} | Delete Custom Dimension Group
*CompanyObjectsAPI* | [**CoaApiTagGroupList**](docs/CompanyObjectsAPI.md#coaapitaggrouplist) | **Get** /coa/api/tag-group | List Custom Dimension Groups
*CompanyObjectsAPI* | [**CoaApiTagGroupPartialUpdate**](docs/CompanyObjectsAPI.md#coaapitaggrouppartialupdate) | **Patch** /coa/api/tag-group/{id} | Partial Update Custom Dimension Group
*CompanyObjectsAPI* | [**CoaApiTagGroupRetrieve**](docs/CompanyObjectsAPI.md#coaapitaggroupretrieve) | **Get** /coa/api/tag-group/{id} | Retrieve Custom Dimension Group
*CompanyObjectsAPI* | [**CoaApiTagGroupUpdate**](docs/CompanyObjectsAPI.md#coaapitaggroupupdate) | **Put** /coa/api/tag-group/{id} | Update Custom Dimension Group
*CompanyObjectsAPI* | [**CoaApiTagList**](docs/CompanyObjectsAPI.md#coaapitaglist) | **Get** /coa/api/tag | List Custom Dimensions
*CompanyObjectsAPI* | [**CoaApiTagPartialUpdate**](docs/CompanyObjectsAPI.md#coaapitagpartialupdate) | **Patch** /coa/api/tag/{id} | Partial Update Custom Dimension
*CompanyObjectsAPI* | [**CoaApiTagRetrieve**](docs/CompanyObjectsAPI.md#coaapitagretrieve) | **Get** /coa/api/tag/{id} | Retrieve Custom Dimension
*CompanyObjectsAPI* | [**CoaApiTagUpdate**](docs/CompanyObjectsAPI.md#coaapitagupdate) | **Put** /coa/api/tag/{id} | Update Custom Dimension
*CompanyObjectsAPI* | [**CoaApiVendorCreate**](docs/CompanyObjectsAPI.md#coaapivendorcreate) | **Post** /coa/api/vendor | Create Vendor
*CompanyObjectsAPI* | [**CoaApiVendorDestroy**](docs/CompanyObjectsAPI.md#coaapivendordestroy) | **Delete** /coa/api/vendor/{id} | Delete Vendor
*CompanyObjectsAPI* | [**CoaApiVendorList**](docs/CompanyObjectsAPI.md#coaapivendorlist) | **Get** /coa/api/vendor | List Vendors
*CompanyObjectsAPI* | [**CoaApiVendorPartialUpdate**](docs/CompanyObjectsAPI.md#coaapivendorpartialupdate) | **Patch** /coa/api/vendor/{id} | Partial Update Vendor
*CompanyObjectsAPI* | [**CoaApiVendorRetrieve**](docs/CompanyObjectsAPI.md#coaapivendorretrieve) | **Get** /coa/api/vendor/{id} | Retrieve Vendor
*CompanyObjectsAPI* | [**CoaApiVendorUpdate**](docs/CompanyObjectsAPI.md#coaapivendorupdate) | **Put** /coa/api/vendor/{id} | Update Vendor
*CoreAccountingAPI* | [**CoaApiBudgetsAccountsCreate**](docs/CoreAccountingAPI.md#coaapibudgetsaccountscreate) | **Post** /coa/api/budgets/{budget_pk}/accounts | Create Budget
*CoreAccountingAPI* | [**CoaApiBudgetsAccountsDestroy**](docs/CoreAccountingAPI.md#coaapibudgetsaccountsdestroy) | **Delete** /coa/api/budgets/{budget_pk}/accounts/{id} | Delete Budget Account
*CoreAccountingAPI* | [**CoaApiBudgetsAccountsList**](docs/CoreAccountingAPI.md#coaapibudgetsaccountslist) | **Get** /coa/api/budgets/{budget_pk}/accounts | List Budget Accounts
*CoreAccountingAPI* | [**CoaApiBudgetsAccountsPartialUpdate**](docs/CoreAccountingAPI.md#coaapibudgetsaccountspartialupdate) | **Patch** /coa/api/budgets/{budget_pk}/accounts/{id} | Partial Update Budget Account
*CoreAccountingAPI* | [**CoaApiBudgetsAccountsRetrieve**](docs/CoreAccountingAPI.md#coaapibudgetsaccountsretrieve) | **Get** /coa/api/budgets/{budget_pk}/accounts/{id} | Retrieve Budget Account
*CoreAccountingAPI* | [**CoaApiBudgetsAccountsUpdate**](docs/CoreAccountingAPI.md#coaapibudgetsaccountsupdate) | **Put** /coa/api/budgets/{budget_pk}/accounts/{id} | Update Budget Account
*CoreAccountingAPI* | [**CoaApiBudgetsCreate**](docs/CoreAccountingAPI.md#coaapibudgetscreate) | **Post** /coa/api/budgets | Create Budget
*CoreAccountingAPI* | [**CoaApiBudgetsDestroy**](docs/CoreAccountingAPI.md#coaapibudgetsdestroy) | **Delete** /coa/api/budgets/{id} | Delete Budget
*CoreAccountingAPI* | [**CoaApiBudgetsList**](docs/CoreAccountingAPI.md#coaapibudgetslist) | **Get** /coa/api/budgets | List Budgets
*CoreAccountingAPI* | [**CoaApiBudgetsPartialUpdate**](docs/CoreAccountingAPI.md#coaapibudgetspartialupdate) | **Patch** /coa/api/budgets/{id} | Partial Update Budget
*CoreAccountingAPI* | [**CoaApiBudgetsRetrieve**](docs/CoreAccountingAPI.md#coaapibudgetsretrieve) | **Get** /coa/api/budgets/{id} | Retrieve Budget
*CoreAccountingAPI* | [**CoaApiBudgetsUpdate**](docs/CoreAccountingAPI.md#coaapibudgetsupdate) | **Put** /coa/api/budgets/{id} | Update Budget
*CoreAccountingAPI* | [**CoaApiDepartmentBulkSearchCreate**](docs/CoreAccountingAPI.md#coaapidepartmentbulksearchcreate) | **Post** /coa/api/department/bulk-search | Bulk Search Departments by Name
*CoreAccountingAPI* | [**CoaApiFixedAssetCreate**](docs/CoreAccountingAPI.md#coaapifixedassetcreate) | **Post** /coa/api/fixed-asset | Create Fixed Asset
*CoreAccountingAPI* | [**CoaApiFixedAssetDestroy**](docs/CoreAccountingAPI.md#coaapifixedassetdestroy) | **Delete** /coa/api/fixed-asset/{id} | Delete Fixed Asset
*CoreAccountingAPI* | [**CoaApiFixedAssetList**](docs/CoreAccountingAPI.md#coaapifixedassetlist) | **Get** /coa/api/fixed-asset | List Fixed Assets
*CoreAccountingAPI* | [**CoaApiFixedAssetPartialUpdate**](docs/CoreAccountingAPI.md#coaapifixedassetpartialupdate) | **Patch** /coa/api/fixed-asset/{id} | Partial Update Fixed Asset
*CoreAccountingAPI* | [**CoaApiFixedAssetRetrieve**](docs/CoreAccountingAPI.md#coaapifixedassetretrieve) | **Get** /coa/api/fixed-asset/{id} | Retrieve Fixed Asset
*CoreAccountingAPI* | [**CoaApiFixedAssetUpdate**](docs/CoreAccountingAPI.md#coaapifixedassetupdate) | **Put** /coa/api/fixed-asset/{id} | Update Fixed Asset
*CoreAccountingAPI* | [**CoaApiIntercompanyJournalEntryBalanceCreate**](docs/CoreAccountingAPI.md#coaapiintercompanyjournalentrybalancecreate) | **Post** /coa/api/intercompany-journal-entry/balance | Balance Intercompany Journal Entry
*CoreAccountingAPI* | [**CoaApiIntercompanyJournalEntryCreate**](docs/CoreAccountingAPI.md#coaapiintercompanyjournalentrycreate) | **Post** /coa/api/intercompany-journal-entry | Create Intercompany Journal Entry
*CoreAccountingAPI* | [**CoaApiIntercompanyJournalEntryDestroy**](docs/CoreAccountingAPI.md#coaapiintercompanyjournalentrydestroy) | **Delete** /coa/api/intercompany-journal-entry/{id} | Delete Intercompany Journal Entry
*CoreAccountingAPI* | [**CoaApiIntercompanyJournalEntryList**](docs/CoreAccountingAPI.md#coaapiintercompanyjournalentrylist) | **Get** /coa/api/intercompany-journal-entry | List Intercompany Journal Entries
*CoreAccountingAPI* | [**CoaApiIntercompanyJournalEntryPartialUpdate**](docs/CoreAccountingAPI.md#coaapiintercompanyjournalentrypartialupdate) | **Patch** /coa/api/intercompany-journal-entry/{id} | Partial Update Intercompany Journal Entry
*CoreAccountingAPI* | [**CoaApiIntercompanyJournalEntryRetrieve**](docs/CoreAccountingAPI.md#coaapiintercompanyjournalentryretrieve) | **Get** /coa/api/intercompany-journal-entry/{id} | Get Intercompany Journal Entry
*CoreAccountingAPI* | [**CoaApiIntercompanyJournalEntryUpdate**](docs/CoreAccountingAPI.md#coaapiintercompanyjournalentryupdate) | **Put** /coa/api/intercompany-journal-entry/{id} | Update Intercompany Journal Entry
*CoreAccountingAPI* | [**CoaApiJournalEntryCreate**](docs/CoreAccountingAPI.md#coaapijournalentrycreate) | **Post** /coa/api/journal_entry | Create Journal Entry
*CoreAccountingAPI* | [**CoaApiJournalEntryDestroy**](docs/CoreAccountingAPI.md#coaapijournalentrydestroy) | **Delete** /coa/api/journal_entry/{id} | Delete Journal Entry
*CoreAccountingAPI* | [**CoaApiJournalEntryList**](docs/CoreAccountingAPI.md#coaapijournalentrylist) | **Get** /coa/api/journal_entry | List Journal Entries
*CoreAccountingAPI* | [**CoaApiJournalEntryPartialUpdate**](docs/CoreAccountingAPI.md#coaapijournalentrypartialupdate) | **Patch** /coa/api/journal_entry/{id} | Partial Update Journal Entry
*CoreAccountingAPI* | [**CoaApiJournalEntryRetrieve**](docs/CoreAccountingAPI.md#coaapijournalentryretrieve) | **Get** /coa/api/journal_entry/{id} | Retrieve Journal Entry
*CoreAccountingAPI* | [**CoaApiJournalEntryUpdate**](docs/CoreAccountingAPI.md#coaapijournalentryupdate) | **Put** /coa/api/journal_entry/{id} | Update Journal Entry
*CoreAccountingAPI* | [**CoaApiTagBulkSearchCreate**](docs/CoreAccountingAPI.md#coaapitagbulksearchcreate) | **Post** /coa/api/tag/bulk-search | Bulk Search Custom Dimensions by Name
*CoreAccountingAPI* | [**CoaApiTransactionBillPaymentsCreate**](docs/CoreAccountingAPI.md#coaapitransactionbillpaymentscreate) | **Post** /coa/api/transaction/{transaction_id}/bill_payments | 
*CoreAccountingAPI* | [**CoaApiTransactionCreditMemoPaymentsCreate**](docs/CoreAccountingAPI.md#coaapitransactioncreditmemopaymentscreate) | **Post** /coa/api/transaction/{transaction_id}/credit_memo_payments | 
*CoreAccountingAPI* | [**CoaApiTransactionDebitMemoPaymentsCreate**](docs/CoreAccountingAPI.md#coaapitransactiondebitmemopaymentscreate) | **Post** /coa/api/transaction/{transaction_id}/debit_memo_payments | 
*CoreAccountingAPI* | [**CoaApiTransactionDestroy**](docs/CoreAccountingAPI.md#coaapitransactiondestroy) | **Delete** /coa/api/transaction/{id} | 
*CoreAccountingAPI* | [**CoaApiTransactionInvoicePaymentsCreate**](docs/CoreAccountingAPI.md#coaapitransactioninvoicepaymentscreate) | **Post** /coa/api/transaction/{transaction_id}/invoice_payments | 
*CoreAccountingAPI* | [**CoaApiTransactionPartialUpdate**](docs/CoreAccountingAPI.md#coaapitransactionpartialupdate) | **Patch** /coa/api/transaction/{id} | Partial Update Chart Transaction
*CoreAccountingAPI* | [**CoaApiTransactionRetrieve**](docs/CoreAccountingAPI.md#coaapitransactionretrieve) | **Get** /coa/api/transaction | List Chart Transactions
*CoreAccountingAPI* | [**CoaApiTransactionRetrieve2**](docs/CoreAccountingAPI.md#coaapitransactionretrieve2) | **Get** /coa/api/transaction/{id} | Retrieve Chart Transaction
*CoreAccountingAPI* | [**CoaApiTransactionTotalsRetrieve**](docs/CoreAccountingAPI.md#coaapitransactiontotalsretrieve) | **Get** /coa/api/transaction/totals | 
*CoreAccountingAPI* | [**CoaApiTransactionUpdate**](docs/CoreAccountingAPI.md#coaapitransactionupdate) | **Put** /coa/api/transaction/{id} | Update Chart Transaction
*CoreAccountingAPI* | [**CoaApiVendorBulkSearchCreate**](docs/CoreAccountingAPI.md#coaapivendorbulksearchcreate) | **Post** /coa/api/vendor/bulk-search | Bulk Search Vendors by External ID or Name
*CoreAccountingAPI* | [**CoaApiVendorContactsCreate**](docs/CoreAccountingAPI.md#coaapivendorcontactscreate) | **Post** /coa/api/vendor/{id}/contacts | Create Vendor Contact
*CoreAccountingAPI* | [**CoaApiVendorContactsList**](docs/CoreAccountingAPI.md#coaapivendorcontactslist) | **Get** /coa/api/vendor/{id}/contacts | List Vendor Contacts
*CustomFieldsAPI* | [**CaApiV1CustomFieldsReorderCreate**](docs/CustomFieldsAPI.md#caapiv1customfieldsreordercreate) | **Post** /ca/api/v1/custom-fields/reorder | Reorder Custom Fields
*FinancialStatementsAPI* | [**CaApiBalanceSheetComparativeRetrieve**](docs/FinancialStatementsAPI.md#caapibalancesheetcomparativeretrieve) | **Get** /ca/api/balance-sheet/comparative | Get Comparative Balance Sheet
*FinancialStatementsAPI* | [**CaApiCashBasisOperatingStatementRetrieve**](docs/FinancialStatementsAPI.md#caapicashbasisoperatingstatementretrieve) | **Get** /ca/api/cash-basis-operating-statement | Get Cash Basis Operating Statement
*FinancialStatementsAPI* | [**CaApiCashBasisRetrieve**](docs/FinancialStatementsAPI.md#caapicashbasisretrieve) | **Get** /ca/api/cash-basis | Get Cash Basis Income Statement
*FinancialStatementsAPI* | [**CaApiCashOperatingStatementTransactionsRetrieve**](docs/FinancialStatementsAPI.md#caapicashoperatingstatementtransactionsretrieve) | **Get** /ca/api/cash-operating-statement/transactions | Get Cash Operating Transactions with Projected Transactions
*FinancialStatementsAPI* | [**CaApiGetBalanceSheetRetrieve**](docs/FinancialStatementsAPI.md#caapigetbalancesheetretrieve) | **Get** /ca/api/get_balance_sheet | Get Balance Sheet
*FinancialStatementsAPI* | [**CaApiGetCashFlowActivityRetrieve**](docs/FinancialStatementsAPI.md#caapigetcashflowactivityretrieve) | **Get** /ca/api/get_cash_flow_activity | Get Cash Flow Activity
*FinancialStatementsAPI* | [**CaApiGetCashFlowRetrieve**](docs/FinancialStatementsAPI.md#caapigetcashflowretrieve) | **Get** /ca/api/get_cash_flow | Get Cash Flow
*FinancialStatementsAPI* | [**CaApiGetIncomeStatementRetrieve**](docs/FinancialStatementsAPI.md#caapigetincomestatementretrieve) | **Get** /ca/api/get_income_statement | Get Income Statement
*FinancialStatementsAPI* | [**CaApiGetTrialBalanceRetrieve**](docs/FinancialStatementsAPI.md#caapigettrialbalanceretrieve) | **Get** /ca/api/get_trial_balance | Get Trial Balance
*FinancialStatementsAPI* | [**CaApiIncomeStatementComparativeRetrieve**](docs/FinancialStatementsAPI.md#caapiincomestatementcomparativeretrieve) | **Get** /ca/api/income-statement/comparative | Get Comparative Income Statement
*FinancialStatementsAPI* | [**CoaApiGeneralLedgerRetrieve**](docs/FinancialStatementsAPI.md#coaapigeneralledgerretrieve) | **Get** /coa/api/general-ledger | Get General Ledger
*IntegrationsAPI* | [**IntegrationsApiV1WebhookCreate**](docs/IntegrationsAPI.md#integrationsapiv1webhookcreate) | **Post** /integrations/api/v1/webhook | Create Webhook
*IntegrationsAPI* | [**IntegrationsApiV1WebhookDestroy**](docs/IntegrationsAPI.md#integrationsapiv1webhookdestroy) | **Delete** /integrations/api/v1/webhook/{id} | Delete Webhook
*IntegrationsAPI* | [**IntegrationsApiV1WebhookEventsList**](docs/IntegrationsAPI.md#integrationsapiv1webhookeventslist) | **Get** /integrations/api/v1/webhook/{id}/events | List Webhook Events
*IntegrationsAPI* | [**IntegrationsApiV1WebhookList**](docs/IntegrationsAPI.md#integrationsapiv1webhooklist) | **Get** /integrations/api/v1/webhook | List Webhooks
*IntegrationsAPI* | [**IntegrationsApiV1WebhookPartialUpdate**](docs/IntegrationsAPI.md#integrationsapiv1webhookpartialupdate) | **Patch** /integrations/api/v1/webhook/{id} | Partial Update Webhook
*IntegrationsAPI* | [**IntegrationsApiV1WebhookRetrieve**](docs/IntegrationsAPI.md#integrationsapiv1webhookretrieve) | **Get** /integrations/api/v1/webhook/{id} | Retrieve Webhook
*IntegrationsAPI* | [**IntegrationsApiV1WebhookUpdate**](docs/IntegrationsAPI.md#integrationsapiv1webhookupdate) | **Put** /integrations/api/v1/webhook/{id} | Update Webhook
*RevenueRecognitionAPI* | [**CreateContract**](docs/RevenueRecognitionAPI.md#createcontract) | **Post** /rr/api/v1/contracts | Create Contract
*RevenueRecognitionAPI* | [**CreateContractBundle**](docs/RevenueRecognitionAPI.md#createcontractbundle) | **Post** /rr/api/v1/contracts/{contract_id}/bundles | Create Contract Bundle
*RevenueRecognitionAPI* | [**CreateContractMilestone**](docs/RevenueRecognitionAPI.md#createcontractmilestone) | **Post** /rr/api/v1/contracts/{contract_id}/milestones | Create Contract Milestone
*RevenueRecognitionAPI* | [**CreateContractSubscription**](docs/RevenueRecognitionAPI.md#createcontractsubscription) | **Post** /rr/api/v1/contracts/{contract_id}/subscriptions | Create Contract Subscription
*RevenueRecognitionAPI* | [**CreateProduct**](docs/RevenueRecognitionAPI.md#createproduct) | **Post** /rr/api/v1/product | Create Contract Product
*RevenueRecognitionAPI* | [**CreateProductBundle**](docs/RevenueRecognitionAPI.md#createproductbundle) | **Post** /rr/api/v1/product-bundles | Create Product Bundle
*RevenueRecognitionAPI* | [**CreateRevenueTransaction**](docs/RevenueRecognitionAPI.md#createrevenuetransaction) | **Post** /rr/api/v1/transactions | Create Revenue Transaction
*RevenueRecognitionAPI* | [**ListContractBundles**](docs/RevenueRecognitionAPI.md#listcontractbundles) | **Get** /rr/api/v1/contracts/{contract_id}/bundles | List Contract Bundles
*RevenueRecognitionAPI* | [**ListContractMilestones**](docs/RevenueRecognitionAPI.md#listcontractmilestones) | **Get** /rr/api/v1/contracts/{contract_id}/milestones | List Contract Milestones
*RevenueRecognitionAPI* | [**ListContractSubscriptions**](docs/RevenueRecognitionAPI.md#listcontractsubscriptions) | **Get** /rr/api/v1/contracts/{contract_id}/subscriptions | List Contract Subscriptions
*RevenueRecognitionAPI* | [**ListContracts**](docs/RevenueRecognitionAPI.md#listcontracts) | **Get** /rr/api/v1/contracts | List Contracts
*RevenueRecognitionAPI* | [**ListProductBundles**](docs/RevenueRecognitionAPI.md#listproductbundles) | **Get** /rr/api/v1/product-bundles | List Product Bundles
*RevenueRecognitionAPI* | [**ListProducts**](docs/RevenueRecognitionAPI.md#listproducts) | **Get** /rr/api/v1/product | List Contract Products
*RevenueRecognitionAPI* | [**ListRevenueTransactions**](docs/RevenueRecognitionAPI.md#listrevenuetransactions) | **Get** /rr/api/v1/transactions | List Revenue Transactions
*RevenueRecognitionAPI* | [**ModifySubscriptionSchedule**](docs/RevenueRecognitionAPI.md#modifysubscriptionschedule) | **Post** /rr/api/v1/modify-subscription-schedule | Modify Subscription Schedule
*RevenueRecognitionAPI* | [**RrApiV1ContractsBulkSearchCreate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsbulksearchcreate) | **Post** /rr/api/v1/contracts/bulk-search | Bulk Search Contracts
*RevenueRecognitionAPI* | [**RrApiV1ContractsBundlesDestroy**](docs/RevenueRecognitionAPI.md#rrapiv1contractsbundlesdestroy) | **Delete** /rr/api/v1/contracts/{contract_id}/bundles/{id} | Delete Contract Bundle
*RevenueRecognitionAPI* | [**RrApiV1ContractsBundlesPartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsbundlespartialupdate) | **Patch** /rr/api/v1/contracts/{contract_id}/bundles/{id} | Partial Update Contract Bundle
*RevenueRecognitionAPI* | [**RrApiV1ContractsBundlesRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1contractsbundlesretrieve) | **Get** /rr/api/v1/contracts/{contract_id}/bundles/{id} | Retrieve Contract Bundle
*RevenueRecognitionAPI* | [**RrApiV1ContractsBundlesUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsbundlesupdate) | **Put** /rr/api/v1/contracts/{contract_id}/bundles/{id} | Update Contract Bundle
*RevenueRecognitionAPI* | [**RrApiV1ContractsDestroy**](docs/RevenueRecognitionAPI.md#rrapiv1contractsdestroy) | **Delete** /rr/api/v1/contracts/{id} | Delete Contract
*RevenueRecognitionAPI* | [**RrApiV1ContractsDuplicateCreate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsduplicatecreate) | **Post** /rr/api/v1/contracts/{id}/duplicate | Duplicate Contract
*RevenueRecognitionAPI* | [**RrApiV1ContractsMilestonesAllocationsPartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsmilestonesallocationspartialupdate) | **Patch** /rr/api/v1/contracts/{contract_id}/milestones/{milestone_id}/allocations | Partial Update Bundle Allocations
*RevenueRecognitionAPI* | [**RrApiV1ContractsMilestonesAllocationsRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1contractsmilestonesallocationsretrieve) | **Get** /rr/api/v1/contracts/{contract_id}/milestones/{milestone_id}/allocations | Get Bundle Allocations
*RevenueRecognitionAPI* | [**RrApiV1ContractsMilestonesAllocationsUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsmilestonesallocationsupdate) | **Put** /rr/api/v1/contracts/{contract_id}/milestones/{milestone_id}/allocations | Update Bundle Allocations
*RevenueRecognitionAPI* | [**RrApiV1ContractsMilestonesDestroy**](docs/RevenueRecognitionAPI.md#rrapiv1contractsmilestonesdestroy) | **Delete** /rr/api/v1/contracts/{contract_id}/milestones/{id} | Delete Contract Milestone
*RevenueRecognitionAPI* | [**RrApiV1ContractsMilestonesPartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsmilestonespartialupdate) | **Patch** /rr/api/v1/contracts/{contract_id}/milestones/{id} | Partial Update Contract Milestone
*RevenueRecognitionAPI* | [**RrApiV1ContractsMilestonesRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1contractsmilestonesretrieve) | **Get** /rr/api/v1/contracts/{contract_id}/milestones/{id} | Retrieve Contract Milestone
*RevenueRecognitionAPI* | [**RrApiV1ContractsMilestonesUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsmilestonesupdate) | **Put** /rr/api/v1/contracts/{contract_id}/milestones/{id} | Update Contract Milestone
*RevenueRecognitionAPI* | [**RrApiV1ContractsPartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractspartialupdate) | **Patch** /rr/api/v1/contracts/{id} | Partial Update Contract
*RevenueRecognitionAPI* | [**RrApiV1ContractsRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1contractsretrieve) | **Get** /rr/api/v1/contracts/{id} | Retrieve Contract
*RevenueRecognitionAPI* | [**RrApiV1ContractsSubscriptionsAllocationsPartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractssubscriptionsallocationspartialupdate) | **Patch** /rr/api/v1/contracts/{contract_id}/subscriptions/{subscription_id}/allocations | Partial Update Bundle Allocations
*RevenueRecognitionAPI* | [**RrApiV1ContractsSubscriptionsAllocationsRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1contractssubscriptionsallocationsretrieve) | **Get** /rr/api/v1/contracts/{contract_id}/subscriptions/{subscription_id}/allocations | Get Bundle Allocations
*RevenueRecognitionAPI* | [**RrApiV1ContractsSubscriptionsAllocationsUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractssubscriptionsallocationsupdate) | **Put** /rr/api/v1/contracts/{contract_id}/subscriptions/{subscription_id}/allocations | Update Bundle Allocations
*RevenueRecognitionAPI* | [**RrApiV1ContractsSubscriptionsDestroy**](docs/RevenueRecognitionAPI.md#rrapiv1contractssubscriptionsdestroy) | **Delete** /rr/api/v1/contracts/{contract_id}/subscriptions/{id} | Delete Contract Subscription
*RevenueRecognitionAPI* | [**RrApiV1ContractsSubscriptionsPartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractssubscriptionspartialupdate) | **Patch** /rr/api/v1/contracts/{contract_id}/subscriptions/{id} | Partial Update Contract Subscription
*RevenueRecognitionAPI* | [**RrApiV1ContractsSubscriptionsRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1contractssubscriptionsretrieve) | **Get** /rr/api/v1/contracts/{contract_id}/subscriptions/{id} | Retrieve Contract Subscription
*RevenueRecognitionAPI* | [**RrApiV1ContractsSubscriptionsUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractssubscriptionsupdate) | **Put** /rr/api/v1/contracts/{contract_id}/subscriptions/{id} | Update Contract Subscription
*RevenueRecognitionAPI* | [**RrApiV1ContractsTerminateCreate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsterminatecreate) | **Post** /rr/api/v1/contracts/{id}/terminate | Terminate Contract
*RevenueRecognitionAPI* | [**RrApiV1ContractsTierPriceOverridesCreate**](docs/RevenueRecognitionAPI.md#rrapiv1contractstierpriceoverridescreate) | **Post** /rr/api/v1/contracts/{contract_id}/tier-price-overrides | Create Contract Tier Price Override
*RevenueRecognitionAPI* | [**RrApiV1ContractsTierPriceOverridesList**](docs/RevenueRecognitionAPI.md#rrapiv1contractstierpriceoverrideslist) | **Get** /rr/api/v1/contracts/{contract_id}/tier-price-overrides | List Contract Tier Price Overrides
*RevenueRecognitionAPI* | [**RrApiV1ContractsUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsupdate) | **Put** /rr/api/v1/contracts/{id} | Update Contract
*RevenueRecognitionAPI* | [**RrApiV1ContractsUsageAllocationsPartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsusageallocationspartialupdate) | **Patch** /rr/api/v1/contracts/{contract_id}/usage/{usage_id}/allocations | Partial Update Bundle Allocations
*RevenueRecognitionAPI* | [**RrApiV1ContractsUsageAllocationsRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1contractsusageallocationsretrieve) | **Get** /rr/api/v1/contracts/{contract_id}/usage/{usage_id}/allocations | Get Bundle Allocations
*RevenueRecognitionAPI* | [**RrApiV1ContractsUsageAllocationsUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsusageallocationsupdate) | **Put** /rr/api/v1/contracts/{contract_id}/usage/{usage_id}/allocations | Update Bundle Allocations
*RevenueRecognitionAPI* | [**RrApiV1ContractsUsageCreate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsusagecreate) | **Post** /rr/api/v1/contracts/{contract_id}/usage | Create Contract Usage Revenue
*RevenueRecognitionAPI* | [**RrApiV1ContractsUsageDestroy**](docs/RevenueRecognitionAPI.md#rrapiv1contractsusagedestroy) | **Delete** /rr/api/v1/contracts/{contract_id}/usage/{id} | Delete Contract Usage Revenue
*RevenueRecognitionAPI* | [**RrApiV1ContractsUsageList**](docs/RevenueRecognitionAPI.md#rrapiv1contractsusagelist) | **Get** /rr/api/v1/contracts/{contract_id}/usage | List Contract Usage Revenue
*RevenueRecognitionAPI* | [**RrApiV1ContractsUsagePartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsusagepartialupdate) | **Patch** /rr/api/v1/contracts/{contract_id}/usage/{id} | Partially Update Contract Usage Revenue
*RevenueRecognitionAPI* | [**RrApiV1ContractsUsageRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1contractsusageretrieve) | **Get** /rr/api/v1/contracts/{contract_id}/usage/{id} | Retrieve Contract Usage Revenue
*RevenueRecognitionAPI* | [**RrApiV1ContractsUsageUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1contractsusageupdate) | **Put** /rr/api/v1/contracts/{contract_id}/usage/{id} | Update Contract Usage Revenue
*RevenueRecognitionAPI* | [**RrApiV1CustomersDestroy**](docs/RevenueRecognitionAPI.md#rrapiv1customersdestroy) | **Delete** /rr/api/v1/customers/{id} | Delete Contract Customer
*RevenueRecognitionAPI* | [**RrApiV1CustomersList**](docs/RevenueRecognitionAPI.md#rrapiv1customerslist) | **Get** /rr/api/v1/customers | List Contract Customers
*RevenueRecognitionAPI* | [**RrApiV1CustomersPartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1customerspartialupdate) | **Patch** /rr/api/v1/customers/{id} | Partial Update Contract Customer
*RevenueRecognitionAPI* | [**RrApiV1CustomersRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1customersretrieve) | **Get** /rr/api/v1/customers/{id} | Retrieve Contract Customer
*RevenueRecognitionAPI* | [**RrApiV1CustomersUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1customersupdate) | **Put** /rr/api/v1/customers/{id} | Update Contract Customer
*RevenueRecognitionAPI* | [**RrApiV1ProductBundlesDestroy**](docs/RevenueRecognitionAPI.md#rrapiv1productbundlesdestroy) | **Delete** /rr/api/v1/product-bundles/{id} | Delete Product Bundle
*RevenueRecognitionAPI* | [**RrApiV1ProductBundlesPartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1productbundlespartialupdate) | **Patch** /rr/api/v1/product-bundles/{id} | Partial Update Product Bundle
*RevenueRecognitionAPI* | [**RrApiV1ProductBundlesRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1productbundlesretrieve) | **Get** /rr/api/v1/product-bundles/{id} | Retrieve Product Bundle
*RevenueRecognitionAPI* | [**RrApiV1ProductBundlesUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1productbundlesupdate) | **Put** /rr/api/v1/product-bundles/{id} | Update Product Bundle
*RevenueRecognitionAPI* | [**RrApiV1ProductDestroy**](docs/RevenueRecognitionAPI.md#rrapiv1productdestroy) | **Delete** /rr/api/v1/product/{id} | Delete Product
*RevenueRecognitionAPI* | [**RrApiV1ProductPartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1productpartialupdate) | **Patch** /rr/api/v1/product/{id} | Partial Update Product
*RevenueRecognitionAPI* | [**RrApiV1ProductRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1productretrieve) | **Get** /rr/api/v1/product/{id} | Retrieve Product
*RevenueRecognitionAPI* | [**RrApiV1ProductUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1productupdate) | **Put** /rr/api/v1/product/{id} | Update Product
*RevenueRecognitionAPI* | [**RrApiV1TransactionsDestroy**](docs/RevenueRecognitionAPI.md#rrapiv1transactionsdestroy) | **Delete** /rr/api/v1/transactions/{id} | Delete Revenue Transaction
*RevenueRecognitionAPI* | [**RrApiV1TransactionsPartialUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1transactionspartialupdate) | **Patch** /rr/api/v1/transactions/{id} | Partial Update Revenue Transaction
*RevenueRecognitionAPI* | [**RrApiV1TransactionsRetrieve**](docs/RevenueRecognitionAPI.md#rrapiv1transactionsretrieve) | **Get** /rr/api/v1/transactions/{id} | Retrieve Revenue Transaction
*RevenueRecognitionAPI* | [**RrApiV1TransactionsUpdate**](docs/RevenueRecognitionAPI.md#rrapiv1transactionsupdate) | **Put** /rr/api/v1/transactions/{id} | Update Revenue Transaction
*RrAPI* | [**RrApiV1ContractsParseCreate**](docs/RrAPI.md#rrapiv1contractsparsecreate) | **Post** /rr/api/v1/contracts/parse | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitSummaryRetrieve**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsummaryretrieve) | **Get** /rr/api/v1/contracts/{contract_id}/prepaid-commit-summary | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsConsumptionCreate**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsconsumptioncreate) | **Post** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{commit_id}/consumption | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsConsumptionDestroy**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsconsumptiondestroy) | **Delete** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{commit_id}/consumption/{id} | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsConsumptionList**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsconsumptionlist) | **Get** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{commit_id}/consumption | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsConsumptionUpdate**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsconsumptionupdate) | **Put** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{commit_id}/consumption/{id} | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsCreate**](docs/RrAPI.md#rrapiv1contractsprepaidcommitscreate) | **Post** /rr/api/v1/contracts/{contract_id}/prepaid-commits | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsDestroy**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsdestroy) | **Delete** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{id} | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsList**](docs/RrAPI.md#rrapiv1contractsprepaidcommitslist) | **Get** /rr/api/v1/contracts/{contract_id}/prepaid-commits | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsPartialUpdate**](docs/RrAPI.md#rrapiv1contractsprepaidcommitspartialupdate) | **Patch** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{id} | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsProcessAdjustmentsCreate**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsprocessadjustmentscreate) | **Post** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{commit_id}/process-adjustments | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsRetrieve**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsretrieve) | **Get** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{id} | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsUpdate**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsupdate) | **Put** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{id} | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsUsageEventsDistinctValuesRetrieve**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsusageeventsdistinctvaluesretrieve) | **Get** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{commit_id}/usage-events/distinct-values | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsUsageEventsList**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsusageeventslist) | **Get** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{commit_id}/usage-events | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsUsageEventsTemplateRetrieve**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsusageeventstemplateretrieve) | **Get** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{commit_id}/usage-events/template | 
*RrAPI* | [**RrApiV1ContractsPrepaidCommitsUsageEventsUploadCreate**](docs/RrAPI.md#rrapiv1contractsprepaidcommitsusageeventsuploadcreate) | **Post** /rr/api/v1/contracts/{contract_id}/prepaid-commits/{commit_id}/usage-events/upload | 
*SettingsAPI* | [**CaApiFileDestroy**](docs/SettingsAPI.md#caapifiledestroy) | **Delete** /ca/api/file/{id} | Delete File
*SettingsAPI* | [**CaApiFileList**](docs/SettingsAPI.md#caapifilelist) | **Get** /ca/api/file | List Files
*SettingsAPI* | [**CaApiFilePartialUpdate**](docs/SettingsAPI.md#caapifilepartialupdate) | **Patch** /ca/api/file/{id} | Patch File
*SettingsAPI* | [**CaApiFileRetrieve**](docs/SettingsAPI.md#caapifileretrieve) | **Get** /ca/api/file/{id} | Get File
*SettingsAPI* | [**CaApiFileUpdate**](docs/SettingsAPI.md#caapifileupdate) | **Put** /ca/api/file/{id} | Update File
*SettingsAPI* | [**CaApiFileUploadCreate**](docs/SettingsAPI.md#caapifileuploadcreate) | **Post** /ca/api/file/upload | Upload File
*SettingsAPI* | [**CaApiUserCurrencyCreate**](docs/SettingsAPI.md#caapiusercurrencycreate) | **Post** /ca/api/user_currency | Create Customer Currencies
*SettingsAPI* | [**CaApiUserCurrencyDestroy**](docs/SettingsAPI.md#caapiusercurrencydestroy) | **Delete** /ca/api/user_currency/{id} | Delete Customer Currencies
*SettingsAPI* | [**CaApiUserCurrencyList**](docs/SettingsAPI.md#caapiusercurrencylist) | **Get** /ca/api/user_currency | List Customer Currencies
*SettingsAPI* | [**CaApiUserCurrencyPartialUpdate**](docs/SettingsAPI.md#caapiusercurrencypartialupdate) | **Patch** /ca/api/user_currency/{id} | Partial Update Customer Currencies
*SettingsAPI* | [**CaApiUserCurrencyRateRetrieve**](docs/SettingsAPI.md#caapiusercurrencyrateretrieve) | **Get** /ca/api/user_currency/rate | Get Currency Exchange Rate
*SettingsAPI* | [**CaApiUserCurrencyRetrieve**](docs/SettingsAPI.md#caapiusercurrencyretrieve) | **Get** /ca/api/user_currency/{id} | Retrieve Customer Currencies
*SettingsAPI* | [**CaApiUserCurrencyUpdate**](docs/SettingsAPI.md#caapiusercurrencyupdate) | **Put** /ca/api/user_currency/{id} | Update Customer Currencies
*SettingsAPI* | [**CaApiUserCurrencyWithRateRetrieve**](docs/SettingsAPI.md#caapiusercurrencywithrateretrieve) | **Get** /ca/api/user_currency/with_rate | Get Currencies Exchange Rates for Currency
*SettingsAPI* | [**CoaApiEntityCreate**](docs/SettingsAPI.md#coaapientitycreate) | **Post** /coa/api/entity | Create Chart Entity
*SettingsAPI* | [**CoaApiEntityDestroy**](docs/SettingsAPI.md#coaapientitydestroy) | **Delete** /coa/api/entity/{id} | Delete Chart Entity
*SettingsAPI* | [**CoaApiEntityForIntercompanyList**](docs/SettingsAPI.md#coaapientityforintercompanylist) | **Get** /coa/api/entity/for-intercompany | List All Entities for Intercompany JE
*SettingsAPI* | [**CoaApiEntityList**](docs/SettingsAPI.md#coaapientitylist) | **Get** /coa/api/entity | List Chart Entities
*SettingsAPI* | [**CoaApiEntityLogoCreate**](docs/SettingsAPI.md#coaapientitylogocreate) | **Post** /coa/api/entity/{id}/logo | Upload Chart Entity Logo
*SettingsAPI* | [**CoaApiEntityPartialUpdate**](docs/SettingsAPI.md#coaapientitypartialupdate) | **Patch** /coa/api/entity/{id} | Partial Update Chart Entity
*SettingsAPI* | [**CoaApiEntityRetrieve**](docs/SettingsAPI.md#coaapientityretrieve) | **Get** /coa/api/entity/{id} | Retrieve Chart Entity
*SettingsAPI* | [**CoaApiEntityUpdate**](docs/SettingsAPI.md#coaapientityupdate) | **Put** /coa/api/entity/{id} | Update Chart Entity
*SettingsAPI* | [**SettingsPartialUpdateChartAccountSettings**](docs/SettingsAPI.md#settingspartialupdatechartaccountsettings) | **Patch** /coa/api/chart-account-settings | Partially Update Chart Account Settings
*SettingsAPI* | [**SettingsRetrieveChartAccountSettings**](docs/SettingsAPI.md#settingsretrievechartaccountsettings) | **Get** /coa/api/chart-account-settings | Retrieve Chart Account Settings
*SettingsAPI* | [**SettingsUpdateChartAccountSettings**](docs/SettingsAPI.md#settingsupdatechartaccountsettings) | **Put** /coa/api/chart-account-settings | Update Chart Account Settings


## Documentation For Models

 - [AccountCashflowClassificationEnum](docs/AccountCashflowClassificationEnum.md)
 - [AccountSubtypeEnum](docs/AccountSubtypeEnum.md)
 - [AccountTypeEnum](docs/AccountTypeEnum.md)
 - [AccountingBill](docs/AccountingBill.md)
 - [AccountingBillItaBillType](docs/AccountingBillItaBillType.md)
 - [AccountingBillLine](docs/AccountingBillLine.md)
 - [AccountingBillPayment](docs/AccountingBillPayment.md)
 - [AccountingBillPaymentStatus](docs/AccountingBillPaymentStatus.md)
 - [AccountingBillPaymentStatusEnum](docs/AccountingBillPaymentStatusEnum.md)
 - [AccountingBillTaxBehavior](docs/AccountingBillTaxBehavior.md)
 - [AccountingBillTerms](docs/AccountingBillTerms.md)
 - [AccountingCreditMemo](docs/AccountingCreditMemo.md)
 - [AccountingCreditMemoApplicationStatus](docs/AccountingCreditMemoApplicationStatus.md)
 - [AccountingCreditMemoLine](docs/AccountingCreditMemoLine.md)
 - [AccountingCreditMemoPayment](docs/AccountingCreditMemoPayment.md)
 - [AccountingDebitMemo](docs/AccountingDebitMemo.md)
 - [AccountingDebitMemoLine](docs/AccountingDebitMemoLine.md)
 - [AccountingDebitMemoPayment](docs/AccountingDebitMemoPayment.md)
 - [AccountingInvoice](docs/AccountingInvoice.md)
 - [AccountingInvoiceContractCustomFieldsInnerValue](docs/AccountingInvoiceContractCustomFieldsInnerValue.md)
 - [AccountingInvoiceJournalEntry](docs/AccountingInvoiceJournalEntry.md)
 - [AccountingInvoiceJournalEntryTypeEnum](docs/AccountingInvoiceJournalEntryTypeEnum.md)
 - [AccountingInvoiceLine](docs/AccountingInvoiceLine.md)
 - [AccountingInvoiceList](docs/AccountingInvoiceList.md)
 - [AccountingInvoicePayment](docs/AccountingInvoicePayment.md)
 - [AccountingInvoicePaymentSource](docs/AccountingInvoicePaymentSource.md)
 - [AccountingInvoicePaymentSourceEnum](docs/AccountingInvoicePaymentSourceEnum.md)
 - [AccountingInvoicePaymentStatus](docs/AccountingInvoicePaymentStatus.md)
 - [AmortizationSchedule](docs/AmortizationSchedule.md)
 - [ApplicationStatusEnum](docs/ApplicationStatusEnum.md)
 - [AsyncTask](docs/AsyncTask.md)
 - [AsyncTaskStatusEnum](docs/AsyncTaskStatusEnum.md)
 - [BankAccount](docs/BankAccount.md)
 - [BankAccountType](docs/BankAccountType.md)
 - [BankAccountTypeEnum](docs/BankAccountTypeEnum.md)
 - [BankFeed](docs/BankFeed.md)
 - [BankTransaction](docs/BankTransaction.md)
 - [BillTypeEnum](docs/BillTypeEnum.md)
 - [BillingFrequencyEnum](docs/BillingFrequencyEnum.md)
 - [BlankEnum](docs/BlankEnum.md)
 - [BreakdownTypeEnum](docs/BreakdownTypeEnum.md)
 - [Budget](docs/Budget.md)
 - [BudgetAccount](docs/BudgetAccount.md)
 - [BulkApplyInvoicePayment](docs/BulkApplyInvoicePayment.md)
 - [BulkApplyInvoicePaymentFilters](docs/BulkApplyInvoicePaymentFilters.md)
 - [BulkBill](docs/BulkBill.md)
 - [BulkBillSearch](docs/BulkBillSearch.md)
 - [BulkContract](docs/BulkContract.md)
 - [BulkContractSearch](docs/BulkContractSearch.md)
 - [BulkCreateInvoices](docs/BulkCreateInvoices.md)
 - [BulkCreditMemo](docs/BulkCreditMemo.md)
 - [BulkCreditMemoSearch](docs/BulkCreditMemoSearch.md)
 - [BulkDebitMemo](docs/BulkDebitMemo.md)
 - [BulkDebitMemoSearch](docs/BulkDebitMemoSearch.md)
 - [BulkDepartment](docs/BulkDepartment.md)
 - [BulkDepartmentSearch](docs/BulkDepartmentSearch.md)
 - [BulkInvoice](docs/BulkInvoice.md)
 - [BulkInvoiceSearch](docs/BulkInvoiceSearch.md)
 - [BulkMatchTransactionRequest](docs/BulkMatchTransactionRequest.md)
 - [BulkTag](docs/BulkTag.md)
 - [BulkTagSearch](docs/BulkTagSearch.md)
 - [BulkVendor](docs/BulkVendor.md)
 - [BulkVendorSearch](docs/BulkVendorSearch.md)
 - [BulkVendorVendorTypeEnum](docs/BulkVendorVendorTypeEnum.md)
 - [CaApiBalanceSheetComparativeRetrieve200Response](docs/CaApiBalanceSheetComparativeRetrieve200Response.md)
 - [CaApiBalanceSheetComparativeRetrieve200ResponseBalanceSheetInner](docs/CaApiBalanceSheetComparativeRetrieve200ResponseBalanceSheetInner.md)
 - [CaApiBankFeedCreate201Response](docs/CaApiBankFeedCreate201Response.md)
 - [CaApiBankFeedCreate201ResponseSkippedTransactionsInner](docs/CaApiBankFeedCreate201ResponseSkippedTransactionsInner.md)
 - [CaApiGetBalanceSheetRetrieve200Response](docs/CaApiGetBalanceSheetRetrieve200Response.md)
 - [CaApiGetBalanceSheetRetrieve200ResponseBalanceSheetInner](docs/CaApiGetBalanceSheetRetrieve200ResponseBalanceSheetInner.md)
 - [CaApiGetBalanceSheetRetrieve200ResponseBalanceSheetInnerYYYYMMDD](docs/CaApiGetBalanceSheetRetrieve200ResponseBalanceSheetInnerYYYYMMDD.md)
 - [CaApiGetCashFlowActivityRetrieve200Response](docs/CaApiGetCashFlowActivityRetrieve200Response.md)
 - [CaApiGetCashFlowActivityRetrieve200ResponseTransactionActivityValue](docs/CaApiGetCashFlowActivityRetrieve200ResponseTransactionActivityValue.md)
 - [CaApiGetCashFlowRetrieve200Response](docs/CaApiGetCashFlowRetrieve200Response.md)
 - [CaApiGetCashFlowRetrieve200ResponseCashFlowInner](docs/CaApiGetCashFlowRetrieve200ResponseCashFlowInner.md)
 - [CaApiGetCashFlowRetrieve200ResponseCashFlowInnerTransactionActivity](docs/CaApiGetCashFlowRetrieve200ResponseCashFlowInnerTransactionActivity.md)
 - [CaApiGetIncomeStatementRetrieve200Response](docs/CaApiGetIncomeStatementRetrieve200Response.md)
 - [CaApiGetIncomeStatementRetrieve200ResponseIncomeStatementInner](docs/CaApiGetIncomeStatementRetrieve200ResponseIncomeStatementInner.md)
 - [CaApiIncomeStatementComparativeRetrieve200Response](docs/CaApiIncomeStatementComparativeRetrieve200Response.md)
 - [CaApiV1CustomFieldsReorderCreateRequest](docs/CaApiV1CustomFieldsReorderCreateRequest.md)
 - [CalculatePaymentInput](docs/CalculatePaymentInput.md)
 - [CalculatePaymentOutput](docs/CalculatePaymentOutput.md)
 - [ChartAccount](docs/ChartAccount.md)
 - [ChartAccountSettings](docs/ChartAccountSettings.md)
 - [ChartEntity](docs/ChartEntity.md)
 - [ChartEntityMinimal](docs/ChartEntityMinimal.md)
 - [ChartTransaction](docs/ChartTransaction.md)
 - [CoaApiIntercompanyJournalEntryBalanceCreateRequest](docs/CoaApiIntercompanyJournalEntryBalanceCreateRequest.md)
 - [CoaApiTransactionMergeCreateRequest](docs/CoaApiTransactionMergeCreateRequest.md)
 - [CoaApiV1BillEmptyTransactionDefaultDepartmentTagsRetrieve200Response](docs/CoaApiV1BillEmptyTransactionDefaultDepartmentTagsRetrieve200Response.md)
 - [CoaApiV1BillEmptyTransactionDefaultDepartmentTagsRetrieve200ResponseDepartment](docs/CoaApiV1BillEmptyTransactionDefaultDepartmentTagsRetrieve200ResponseDepartment.md)
 - [CoaApiV1BillEmptyTransactionDefaultDepartmentTagsRetrieve200ResponseTagsInner](docs/CoaApiV1BillEmptyTransactionDefaultDepartmentTagsRetrieve200ResponseTagsInner.md)
 - [ConfirmTransactionSelectionRequest](docs/ConfirmTransactionSelectionRequest.md)
 - [Contract](docs/Contract.md)
 - [ContractBundle](docs/ContractBundle.md)
 - [ContractBundleLine](docs/ContractBundleLine.md)
 - [ContractCustomer](docs/ContractCustomer.md)
 - [ContractCustomerSource](docs/ContractCustomerSource.md)
 - [ContractDuplicateResponse](docs/ContractDuplicateResponse.md)
 - [ContractMilestone](docs/ContractMilestone.md)
 - [ContractPrepaidCommit](docs/ContractPrepaidCommit.md)
 - [ContractPrepaidCommitConsumption](docs/ContractPrepaidCommitConsumption.md)
 - [ContractPrepaidCommitStatusEnum](docs/ContractPrepaidCommitStatusEnum.md)
 - [ContractProductBundle](docs/ContractProductBundle.md)
 - [ContractProductBundleLine](docs/ContractProductBundleLine.md)
 - [ContractProductBundleLineRead](docs/ContractProductBundleLineRead.md)
 - [ContractProductBundleLineUpdate](docs/ContractProductBundleLineUpdate.md)
 - [ContractProductBundleRead](docs/ContractProductBundleRead.md)
 - [ContractProductBundleUpdate](docs/ContractProductBundleUpdate.md)
 - [ContractStatusEnum](docs/ContractStatusEnum.md)
 - [ContractSubscription](docs/ContractSubscription.md)
 - [ContractSubscriptionLine](docs/ContractSubscriptionLine.md)
 - [ContractUsage](docs/ContractUsage.md)
 - [CostAllocation](docs/CostAllocation.md)
 - [CostAllocationLine](docs/CostAllocationLine.md)
 - [CreditMemoPaymentInput](docs/CreditMemoPaymentInput.md)
 - [CreditMemoTypeEnum](docs/CreditMemoTypeEnum.md)
 - [CustomField](docs/CustomField.md)
 - [CustomerCurrency](docs/CustomerCurrency.md)
 - [Department](docs/Department.md)
 - [EmptyTransactionInput](docs/EmptyTransactionInput.md)
 - [EngineUsedEnum](docs/EngineUsedEnum.md)
 - [ErrorResponse](docs/ErrorResponse.md)
 - [FieldTypeEnum](docs/FieldTypeEnum.md)
 - [File](docs/File.md)
 - [FixedAsset](docs/FixedAsset.md)
 - [FixedAssetAutomationMatch](docs/FixedAssetAutomationMatch.md)
 - [FixedAssetAutomationRule](docs/FixedAssetAutomationRule.md)
 - [FixedAssetClass](docs/FixedAssetClass.md)
 - [FixedAssetDepreciation](docs/FixedAssetDepreciation.md)
 - [FixedAssetDisposal](docs/FixedAssetDisposal.md)
 - [FixedAssetStatusEnum](docs/FixedAssetStatusEnum.md)
 - [FixedAssetTransfer](docs/FixedAssetTransfer.md)
 - [GenerageSubscriptionSchedule](docs/GenerageSubscriptionSchedule.md)
 - [GetDefaultPaymentInput](docs/GetDefaultPaymentInput.md)
 - [GetDefaultPaymentOutput](docs/GetDefaultPaymentOutput.md)
 - [IntercompanyJournalEntry](docs/IntercompanyJournalEntry.md)
 - [InvoiceCalculationEnum](docs/InvoiceCalculationEnum.md)
 - [InvoiceReportResponse](docs/InvoiceReportResponse.md)
 - [InvoiceReportResultRow](docs/InvoiceReportResultRow.md)
 - [ItaBillTypeEnum](docs/ItaBillTypeEnum.md)
 - [JournalEntry](docs/JournalEntry.md)
 - [JournalEntryPostResponse](docs/JournalEntryPostResponse.md)
 - [MarkCreditMemoUsed](docs/MarkCreditMemoUsed.md)
 - [MarkDebitMemoUsed](docs/MarkDebitMemoUsed.md)
 - [MarkPaid](docs/MarkPaid.md)
 - [MarkPaidCreditMemo](docs/MarkPaidCreditMemo.md)
 - [MarkPaidDebitMemo](docs/MarkPaidDebitMemo.md)
 - [MarkPaidEmptyTransaction](docs/MarkPaidEmptyTransaction.md)
 - [MarkPaidTransaction](docs/MarkPaidTransaction.md)
 - [MatchTransactionRequest](docs/MatchTransactionRequest.md)
 - [NullEnum](docs/NullEnum.md)
 - [OverageInvoiceCadenceEnum](docs/OverageInvoiceCadenceEnum.md)
 - [PaginatedAccountingCreditMemoList](docs/PaginatedAccountingCreditMemoList.md)
 - [PaginatedAccountingDebitMemoList](docs/PaginatedAccountingDebitMemoList.md)
 - [PaginatedAccountingInvoiceListList](docs/PaginatedAccountingInvoiceListList.md)
 - [PaginatedBankAccountList](docs/PaginatedBankAccountList.md)
 - [PaginatedBankTransactionList](docs/PaginatedBankTransactionList.md)
 - [PaginatedBudgetList](docs/PaginatedBudgetList.md)
 - [PaginatedChartAccountList](docs/PaginatedChartAccountList.md)
 - [PaginatedContractCustomerList](docs/PaginatedContractCustomerList.md)
 - [PaginatedContractList](docs/PaginatedContractList.md)
 - [PaginatedContractMilestoneList](docs/PaginatedContractMilestoneList.md)
 - [PaginatedContractPrepaidCommitConsumptionList](docs/PaginatedContractPrepaidCommitConsumptionList.md)
 - [PaginatedContractPrepaidCommitList](docs/PaginatedContractPrepaidCommitList.md)
 - [PaginatedContractUsageList](docs/PaginatedContractUsageList.md)
 - [PaginatedCostAllocationList](docs/PaginatedCostAllocationList.md)
 - [PaginatedCustomFieldList](docs/PaginatedCustomFieldList.md)
 - [PaginatedCustomerCurrencyList](docs/PaginatedCustomerCurrencyList.md)
 - [PaginatedDepartmentList](docs/PaginatedDepartmentList.md)
 - [PaginatedFileList](docs/PaginatedFileList.md)
 - [PaginatedFixedAssetAutomationMatchList](docs/PaginatedFixedAssetAutomationMatchList.md)
 - [PaginatedFixedAssetAutomationRuleList](docs/PaginatedFixedAssetAutomationRuleList.md)
 - [PaginatedFixedAssetClassList](docs/PaginatedFixedAssetClassList.md)
 - [PaginatedFixedAssetList](docs/PaginatedFixedAssetList.md)
 - [PaginatedIntercompanyJournalEntryList](docs/PaginatedIntercompanyJournalEntryList.md)
 - [PaginatedJournalEntryList](docs/PaginatedJournalEntryList.md)
 - [PaginatedPrepaidUsageEventList](docs/PaginatedPrepaidUsageEventList.md)
 - [PaginatedProductBundleList](docs/PaginatedProductBundleList.md)
 - [PaginatedProductList](docs/PaginatedProductList.md)
 - [PaginatedReconciliationReportV2List](docs/PaginatedReconciliationReportV2List.md)
 - [PaginatedReconciliationReportV2SourceTransactionList](docs/PaginatedReconciliationReportV2SourceTransactionList.md)
 - [PaginatedRevenueTransactionList](docs/PaginatedRevenueTransactionList.md)
 - [PaginatedTierPriceOverrideList](docs/PaginatedTierPriceOverrideList.md)
 - [PaginatedTransactionMatchList](docs/PaginatedTransactionMatchList.md)
 - [PaginatedTransactionTagGroupList](docs/PaginatedTransactionTagGroupList.md)
 - [PaginatedTransactionTagList](docs/PaginatedTransactionTagList.md)
 - [PaginatedVendorContactList](docs/PaginatedVendorContactList.md)
 - [PaginatedVendorList](docs/PaginatedVendorList.md)
 - [PaginatedVendorSummaryList](docs/PaginatedVendorSummaryList.md)
 - [PatchedAccountingBill](docs/PatchedAccountingBill.md)
 - [PatchedAccountingCreditMemo](docs/PatchedAccountingCreditMemo.md)
 - [PatchedAccountingDebitMemo](docs/PatchedAccountingDebitMemo.md)
 - [PatchedAccountingInvoice](docs/PatchedAccountingInvoice.md)
 - [PatchedBankAccount](docs/PatchedBankAccount.md)
 - [PatchedBankTransaction](docs/PatchedBankTransaction.md)
 - [PatchedBudget](docs/PatchedBudget.md)
 - [PatchedBudgetAccount](docs/PatchedBudgetAccount.md)
 - [PatchedChartAccount](docs/PatchedChartAccount.md)
 - [PatchedChartAccountSettings](docs/PatchedChartAccountSettings.md)
 - [PatchedChartEntity](docs/PatchedChartEntity.md)
 - [PatchedChartTransaction](docs/PatchedChartTransaction.md)
 - [PatchedContract](docs/PatchedContract.md)
 - [PatchedContractBundle](docs/PatchedContractBundle.md)
 - [PatchedContractCustomer](docs/PatchedContractCustomer.md)
 - [PatchedContractMilestone](docs/PatchedContractMilestone.md)
 - [PatchedContractPrepaidCommit](docs/PatchedContractPrepaidCommit.md)
 - [PatchedContractProductBundleUpdate](docs/PatchedContractProductBundleUpdate.md)
 - [PatchedContractSubscription](docs/PatchedContractSubscription.md)
 - [PatchedContractUsage](docs/PatchedContractUsage.md)
 - [PatchedCostAllocation](docs/PatchedCostAllocation.md)
 - [PatchedCustomField](docs/PatchedCustomField.md)
 - [PatchedCustomerCurrency](docs/PatchedCustomerCurrency.md)
 - [PatchedDepartment](docs/PatchedDepartment.md)
 - [PatchedFile](docs/PatchedFile.md)
 - [PatchedFixedAsset](docs/PatchedFixedAsset.md)
 - [PatchedFixedAssetAutomationMatch](docs/PatchedFixedAssetAutomationMatch.md)
 - [PatchedFixedAssetAutomationRule](docs/PatchedFixedAssetAutomationRule.md)
 - [PatchedFixedAssetClass](docs/PatchedFixedAssetClass.md)
 - [PatchedIntercompanyJournalEntry](docs/PatchedIntercompanyJournalEntry.md)
 - [PatchedJournalEntryPostResponse](docs/PatchedJournalEntryPostResponse.md)
 - [PatchedProduct](docs/PatchedProduct.md)
 - [PatchedProductBundle](docs/PatchedProductBundle.md)
 - [PatchedReconciliationReportV2](docs/PatchedReconciliationReportV2.md)
 - [PatchedRevenueTransaction](docs/PatchedRevenueTransaction.md)
 - [PatchedTransactionMatch](docs/PatchedTransactionMatch.md)
 - [PatchedTransactionTag](docs/PatchedTransactionTag.md)
 - [PatchedTransactionTagGroup](docs/PatchedTransactionTagGroup.md)
 - [PatchedVendor](docs/PatchedVendor.md)
 - [PatchedVendorCustomField1](docs/PatchedVendorCustomField1.md)
 - [PatchedWebhook](docs/PatchedWebhook.md)
 - [PayeeType](docs/PayeeType.md)
 - [PaymentStatusCdcEnum](docs/PaymentStatusCdcEnum.md)
 - [PaymentTypeEnum](docs/PaymentTypeEnum.md)
 - [PrepaidUsageEvent](docs/PrepaidUsageEvent.md)
 - [PricingModelEnum](docs/PricingModelEnum.md)
 - [Product](docs/Product.md)
 - [ProductBundle](docs/ProductBundle.md)
 - [ProductBundleLine](docs/ProductBundleLine.md)
 - [ProductUsageGroupSummary](docs/ProductUsageGroupSummary.md)
 - [ProductUsageTierSummary](docs/ProductUsageTierSummary.md)
 - [ReconciliationReportV2](docs/ReconciliationReportV2.md)
 - [ReconciliationReportV2SourceTransaction](docs/ReconciliationReportV2SourceTransaction.md)
 - [ReconciliationReportV2StatementTransaction](docs/ReconciliationReportV2StatementTransaction.md)
 - [ReconciliationReportV2StatusEnum](docs/ReconciliationReportV2StatusEnum.md)
 - [ReconciliationReportV2Transaction](docs/ReconciliationReportV2Transaction.md)
 - [ReconciliationReportV2TransactionStatusEnum](docs/ReconciliationReportV2TransactionStatusEnum.md)
 - [RecordConsumptionInput](docs/RecordConsumptionInput.md)
 - [RenewalBehaviorEnum](docs/RenewalBehaviorEnum.md)
 - [RevenueTransaction](docs/RevenueTransaction.md)
 - [Source170Enum](docs/Source170Enum.md)
 - [SourceFc1Enum](docs/SourceFc1Enum.md)
 - [Status372Enum](docs/Status372Enum.md)
 - [TaxBehaviorEnum](docs/TaxBehaviorEnum.md)
 - [TerminateContract](docs/TerminateContract.md)
 - [TerminateContractResponse](docs/TerminateContractResponse.md)
 - [TermsEnum](docs/TermsEnum.md)
 - [TierPriceOverride](docs/TierPriceOverride.md)
 - [TierPriceOverrideSourceEnum](docs/TierPriceOverrideSourceEnum.md)
 - [TransactionMatch](docs/TransactionMatch.md)
 - [TransactionMatchStatusEnum](docs/TransactionMatchStatusEnum.md)
 - [TransactionPaymentInput](docs/TransactionPaymentInput.md)
 - [TransactionTag](docs/TransactionTag.md)
 - [TransactionTagGroup](docs/TransactionTagGroup.md)
 - [TrialBalanceAccount](docs/TrialBalanceAccount.md)
 - [TrialBalanceAccountBalance](docs/TrialBalanceAccountBalance.md)
 - [TrialBalanceData](docs/TrialBalanceData.md)
 - [TrialBalanceResponse](docs/TrialBalanceResponse.md)
 - [TypeF19Enum](docs/TypeF19Enum.md)
 - [Vendor](docs/Vendor.md)
 - [VendorContact](docs/VendorContact.md)
 - [VendorCustomField1](docs/VendorCustomField1.md)
 - [VendorSummary](docs/VendorSummary.md)
 - [VendorType391Enum](docs/VendorType391Enum.md)
 - [VoidBillRequest](docs/VoidBillRequest.md)
 - [VoidCreditMemoRequest](docs/VoidCreditMemoRequest.md)
 - [VoidDebitMemoRequest](docs/VoidDebitMemoRequest.md)
 - [VoidInvoiceRequest](docs/VoidInvoiceRequest.md)
 - [VoidPayment](docs/VoidPayment.md)
 - [Webhook](docs/Webhook.md)
 - [WebhookEvent](docs/WebhookEvent.md)
 - [WebhookTopic](docs/WebhookTopic.md)


## Documentation For Authorization


Authentication schemes defined for the API:
### knoxApiToken

- **Type**: API key
- **API key parameter name**: Authorization
- **Location**: HTTP header

Note, each API key must be added to a map of `map[string]APIKey` where the key is: knoxApiToken and passed in as the auth context for each request.

Example

```go
auth := context.WithValue(
		context.Background(),
		openapi.ContextAPIKeys,
		map[string]openapi.APIKey{
			"knoxApiToken": {Key: "API_KEY_STRING"},
		},
	)
r, err := client.Service.Operation(auth, args)
```


## Documentation for Utility Methods

Due to the fact that model structure members are all pointers, this package contains
a number of utility functions to easily obtain pointers to values of basic types.
Each of these functions takes a value of the given basic type and returns a pointer to it:

* `PtrBool`
* `PtrInt`
* `PtrInt32`
* `PtrInt64`
* `PtrFloat`
* `PtrFloat32`
* `PtrFloat64`
* `PtrString`
* `PtrTime`

## Author

Mateo ([@mateomaple](https://github.com/mateomaple))
