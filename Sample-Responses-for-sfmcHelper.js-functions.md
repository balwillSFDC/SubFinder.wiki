# Welcome to Subscriber Finder 
Subscriber Finder is a Salesforce Marketing Cloud app that allows you to, you guessed it, find your subscribers! If you've ever had administrative responsibilities in Marketing Cloud, one of your very valid fears might be being asked one day "Hey can you find this Subscriber for me?". This is not a simple question to answer in SFMC. Why? Because a Subsciber's data can live in any number of Data Extensions. Now, if you had a stellar Contact Model built in your instance, you may be able to pull 90% of the info in Contact Builder. But, very rarely do you have have all of your data extensions related into your Contact Model. Most of the times, you'll have data extensions sitting in some sub-folders that were used for short-term campaigns. The simplest route - use Subscriber Finder to find 100% of your Subscriber's info in your org. Never be afraid of losing your Subscribers' info again.

## Sample Function Outputs

* ### getAllDataExtensions()
```javascript
// SAMPLE OUTPUT
    {
        Client: { ID: '523005765' },
        PartnerKey: '',
        CreatedDate: '2020-11-18T10:40:04.163',
        ModifiedDate: '2021-02-03T14:36:06.02',
        ObjectID: '557fa41a-6dcf-45d8-ac40-e1c68b86571a',
        CustomerKey: 'CB4EB0FC-D3AA-4B77-AB90-60B11DAFC5E0',
        IsPlatformObject: 'false',
        Name: '_EnterpriseAttribute',
        Description: '',
        IsSendable: 'false',
        IsTestable: 'false',
        DataRetentionPeriodUnitOfMeasure: '0',
        RowBasedRetention: 'false',
        ResetRetentionPeriodOnImport: 'false',
        DeleteAtEndOfRetentionPeriod: 'false',
        RetainUntil: '',
        CategoryID: '1651781',
        Status: 'None'
    }
```

* ### getAllDataExtensionColumns(dataExtensionObject)
```javascript
    // RESULT EXAMPLE
    [
        // This is just 1 column
        {
            Client: { ID: '518000946' },
            PartnerKey: '',
            CreatedDate: '2020-04-07T19:22:56.593',
            ModifiedDate: '2020-04-07T19:22:56.593',
            ObjectID: '3a17fcb1-bdf8-4471-b0a5-edb10a16977b',
            CustomerKey: '[B64D2E50-2105-4611-BBB1-123FE3BC78F5].[TrackingCode]',
            Name: 'TrackingCode',
            DefaultValue: '',
            MaxLength: '256',
            IsRequired: 'false',
            Ordinal: '20',
            IsPrimaryKey: 'false',
            FieldType: 'Text'
        }
    ]
    
```

* ### getMatchingDataExtensionRows(dataExtensionObject, columnName, valueToMatch)
```javascript
    // SAMPLE RESULT
    // It returns a rowset with an array of Column Name and Value objects 
    [
        [
          { Name: 'SubscriptionLogID', Value: '972e4ac5-a50f-4c25-b48c-ec8415a95402' },
          { Name: 'SubscriberKey', Value: '00Q4S000002CsSdUAK' },
          { Name: 'SubscriptionID', Value: 'EmailSub-1' },
          { Name: 'CreatedDate', Value: '' },
          { Name: 'DateUnsubscribed', Value: '' },
          { Name: 'Active', Value: 'True' }
        ],
        [
          { Name: 'SubscriptionLogID',Value: '2057be25-94f9-42e7-b0c5-d450003dd544'},
          { Name: 'SubscriberKey', Value: '00Q4S000002CsSdUAK' },
          { Name: 'SubscriptionID', Value: 'EmailSub-2' },
          { Name: 'CreatedDate', Value: '' },
          { Name: 'DateUnsubscribed', Value: '' },
          { Name: 'Active', Value: 'True' }
        ]
    ]
```

* ### findSubscriber(input)
```javascript
{
    subscriberInfo: [
      {
        Client: {
          ID: '523005765'
        },
        PartnerKey: '',
        CreatedDate: '2021-02-08T12:10:00',
        ID: '1285778568',
        ObjectID: '',
        EmailAddress: 'balwill@salesforce.com',
        Attributes: [
          {
            Name: 'First Name',
            Value: ''
          },
          {
            Name: 'Last Name',
            Value: ''
          }
        ],
        SubscriberKey: '00Q4S000002EZP4UAO',
        Status: 'Active'
      }
    ],
    dataExtensionResults: [
      {
        dataExtension: {
          Client: {
            ID: '523005765'
          },
          PartnerKey: '',
          CreatedDate: '2021-01-28T09:51:52.033',
          ModifiedDate: '2021-01-28T09:51:52.033',
          ObjectID: '7a5f39bb-8061-eb11-a2f1-1402ec938de9',
          CustomerKey: 'User_Salesforce',
          IsPlatformObject: 'false',
          Name: 'User_Salesforce',
          Description: '',
          IsSendable: 'true',
          IsTestable: 'true',
          SendableDataExtensionField: {
            PartnerKey: '',
            ObjectID: '',
            Name: '_ContactKey'
          },
          SendableSubscriberField: {
            Name: '_SubscriberKey'
          },
          DataRetentionPeriodUnitOfMeasure: '0',
          RowBasedRetention: 'false',
          ResetRetentionPeriodOnImport: 'false',
          DeleteAtEndOfRetentionPeriod: 'false',
          RetainUntil: '',
          CategoryID: '1693962',
          Status: 'None'
        },
        column: {
          Client: {
            ID: '523005765'
          },
          PartnerKey: '',
          CreatedDate: '2021-01-28T09:51:52.033',
          ModifiedDate: '2021-01-28T09:51:52.033',
          ObjectID: '815f39bb-8061-eb11-a2f1-1402ec938de9',
          CustomerKey: '[User_Salesforce].[Email]',
          Name: 'Email',
          Scale: '0',
          DefaultValue: '',
          MaxLength: '128',
          IsRequired: 'false',
          Ordinal: '7',
          IsPrimaryKey: 'false',
          FieldType: 'EmailAddress'
        },
        matchingRows: [
          {
            _ContactKey: '0054S000000MwxpQAC',
            AccountId: '',
            CallCenterId: '',
            ContactId: '',
            CreatedById: '0054S000000MwxpQAC',
            DelegatedApproverId: '',
            Email: 'balwill@salesforce.com',
            Id: '0054S000000MwxpQAC',
            IndividualId: '',
            LastModifiedById: '0054S000000MwxpQAC',
            ManagerId: '',
            Name: 'Henry Humana',
            ProfileId: '00e4S000000KNNWQA4',
            UserRoleId: ''
          }
        ],
        folderPath: 'Synchronized Data Extensions'
      },
      {
        dataExtension: {
          Client: {
            ID: '523005765'
          },
          PartnerKey: '',
          CreatedDate: '2021-02-03T08:04:40.913',
          ModifiedDate: '2021-02-03T08:44:01.07',
          ObjectID: '7472e6be-2866-eb11-a2f1-1402ec938de9',
          CustomerKey: '521E2B13-3213-4C9E-970B-DB1B3729E902',
          IsPlatformObject: 'false',
          Name: 'Subscriber',
          Description: '',
          IsSendable: 'false',
          IsTestable: 'false',
          RowBasedRetention: 'false',
          ResetRetentionPeriodOnImport: 'false',
          DeleteAtEndOfRetentionPeriod: 'false',
          RetainUntil: '',
          CategoryID: '1695723',
          Status: 'None'
        },
        column: {
          Client: {
            ID: '523005765'
          },
          PartnerKey: '',
          CreatedDate: '2021-02-03T08:04:40.96',
          ModifiedDate: '2021-02-03T08:44:01.087',
          ObjectID: '8681220c-e642-4eef-acd2-8286666df621',
          CustomerKey: '[521E2B13-3213-4C9E-970B-DB1B3729E902].[EmailAddress]',
          Name: 'EmailAddress',
          Scale: '0',
          DefaultValue: '',
          MaxLength: '254',
          IsRequired: 'true',
          Ordinal: '5',
          IsPrimaryKey: 'false',
          FieldType: 'EmailAddress'
        },
        matchingRows: [
          {
            DateUndeliverable: '',
            DateJoined: '2/8/2021 12:10:00 PM',
            BounceCount: '0',
            SubscriberID: '1285778568',
            Status: 'active',
            SubscriberKey: '00Q4S000002EZP4UAO',
            EmailAddress: 'balwill@salesforce.com',
            Locale: '',
            DateUnsubscribed: '',
            Domain: 'salesforce.com',
            SubscriberType: 'ExactTarget'
          }
        ],
        folderPath: 'Data Extensions > 0 - System > 0.1 - Dataviews > 0.1.3 - System'
      },
      {
        dataExtension: {
          Client: {
            ID: '523005765'
          },
          PartnerKey: '',
          CreatedDate: '2021-02-08T11:11:45.013',
          ModifiedDate: '2021-02-08T11:49:54',
          ObjectID: 'c2d984b2-306a-eb11-a2f1-1402ec938de9',
          CustomerKey: '9F65DB8B-F7D7-45EB-B73A-E0304B830EB0',
          IsPlatformObject: 'false',
          Name: '2_1_1_Master_Emails',
          Description: '',
          IsSendable: 'true',
          IsTestable: 'false',
          SendableDataExtensionField: {
            PartnerKey: '',
            ObjectID: '',
            Name: 'subscriberKey'
          },
          SendableSubscriberField: {
            Name: '_SubscriberKey'
          },
          RowBasedRetention: 'false',
          ResetRetentionPeriodOnImport: 'false',
          DeleteAtEndOfRetentionPeriod: 'false',
          RetainUntil: '',
          CategoryID: '1697783',
          Status: 'None'
        },
        column: {
          Client: {
            ID: '523005765'
          },
          PartnerKey: '',
          CreatedDate: '2021-02-08T11:11:45.03',
          ModifiedDate: '2021-02-08T11:12:00.513',
          ObjectID: 'decf357b-e2b9-48dc-83d6-9fb3cf415b33',
          CustomerKey: '[9F65DB8B-F7D7-45EB-B73A-E0304B830EB0].[Email]',
          Name: 'Email',
          Scale: '0',
          DefaultValue: '',
          MaxLength: '254',
          IsRequired: 'true',
          Ordinal: '1',
          IsPrimaryKey: 'false',
          FieldType: 'EmailAddress'
        },
        matchingRows: [
          {
            Email: 'balwill@salesforce.com',
            subscriberKey: '00Q4S000002EZIsUAO'
          },
          {
            Email: 'balwill@salesforce.com',
            subscriberKey: '00Q4S000002EZNNUA4'
          },
          {
            Email: 'balwill@salesforce.com',
            subscriberKey: '00Q4S000002EZP4UAO'
          }
        ],
        folderPath: 'Data Extensions > 2 - Campaigns > 2.1 - Commercial > 2.1.1 - New Lead Journey'
      }
    ]
  }
```
