## Fetch Sales Order Samples
/api/method/microsynth.microsynth.lab_reporting.fetch_sales_order_samples() GET
### Parameters
```
{
    "web_order_id": "9037231"
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "sales_order": "SO-BAL-24027754",
        "web_order_id": "9037231",
        "samples": [
            {
                "name": "SAMPLE192342",
                "sample_name": "B8166-WI",
                "sequencing_label_id": "SL004426735",
                "label_barcode": "95226098",
                "web_id": "16831396"
            },
            {
                "name": "SAMPLE192343",
                "sample_name": "B8158-WAoligo",
                "sequencing_label_id": "SL004426736",
                "label_barcode": "95226099",
                "web_id": "16831397"
            }
        ]
    }
}
```

## Create Analysis Report
/api/method/microsynth.microsynth.lab_reporting.create_analysis_report() POST
### Parameters 
```
{
    "content": {
        "sales_order": "SO-BAL-24027754",
        "web_order_id": "4103829",
        "report_type": "Mycoplasma",
        "issue_date": "2024-06-20",
        "approved_by": "firstname.secondname@microsynth.ch",
        "customer": "8003",
        "contact_person": "215856",
        "address": "215856",
        "sample_details": [
            {
                "sample": "SAMPLE203520",
                "sample_name": "myFirstSample",
                "reception_date": "2024-07-08 10:00:30",
                "analysis_date": "2024-07-10 12:02:30",
                "analysis_method": "Mycoplasma detection by Real-Time PCR. The analysis was done on a ... Real-Time PCR Detection System (Bio-Rad) and the resulting data were analyzed with ... software.",
                "analysis_result": "This is the HTML result string.",
                "analysis_deviations": "There were no deviations from the standard analysis process.",
                "comment": "This is a sample specific HTML comment."
            },
            {
                "sample": "SAMPLE203521",
                "sample_name": "mySecondSample",
                "reception_date": "2024-07-08 10:00:30",
                "analysis_date": "2024-07-10 12:02:30",
                "analysis_method": "Description of the Analysis Method as HTML string",
                "analysis_result": "This is the HTML result string.",
                "analysis_deviations": "There were no deviations from the standard analysis process.",
                "comment": "This is a sample specific HTML comment."
            }
        ],
        "comment": "comment on report level",
        "disclaimer": "The results refer only to the portion of the sample Microsynth has analyzed. They might not be assigned unconditionally to the whole sample. Microsynth shall not in any event be liable for incidential, consequential or special damages in relation with carried out analysis and corresponding results.<br>This report is the confidential property of the client addressed. The report may only be reproduced in full. Publication of extracts from this report is not permitted without written approval from Microsynth."
    }
}
```
### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
        "reference": "AR-2400001"
    }
}
```

## Transmit Analysis Reports
/api/method/microsynth.microsynth.lab_reporting.transmit_analysis_reports() POST
### Parameters 
```
{
    "content": {
          "sales_order": "SO-BAL-24027754",
          "web_order_id": "4103829",
          "cc_mails": [ "me@mail.com", "somebody@mail.com" ],
          "analysis_reports": [ "AR-2400001", "AR-2400002" ]           
    }
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
    }
}
```

## Set Sample Labels Processed
/api/method/microsynth.microsynth.lab_reporting.set_sample_labels_processed() POST
### Parameters 
```
{
    "samples":  [ "SAMPLE204574", "SAMPLE204575" ]
}
```

### Response
```
{
    "message": {
        "success": true,
        "message": "OK",
    }
}
```

### Behavior
* Look up the given Samples
* Find their Sequencing Label ("Barcode Label")
* Set the status of the Sequencing Label to `processed`