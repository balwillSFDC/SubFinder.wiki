Sample Function Outputs
getAllDataExtensions()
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
getAllDataExtensionColumns(dataExtensionObject)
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
    
getMatchingDataExtensionRows(dataExtensionObject, columnName, valueToMatch)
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