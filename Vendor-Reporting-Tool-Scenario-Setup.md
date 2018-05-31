Vendor Reporting Tool Scenario Setup:

    PASS, GET TO BIND FLOW: 
        In Vendor Reporting Tool:
            address: 4760 Preston Rd., Frisco, Tx 75034
            name: Any unique name not already in database
            age: Must be 16 or older
            CIS Auto & CIS Home: Must be 800 or greater

            switch all vendor reports to "Yes"
            check that all report status are "200"

        In Quote Flow:
            Contact Info page: 
                Match info entered in VRT
            Add Vehicle page: 
                Select a common vehicle 2014 or higher
                note: Selecting old, exotic, rare, expensive, or sports vehicles may throw a QNB
            Vehicle Info page: 
                Yes to anti-theft system
                No to salvage title
                Yes to parked at same address as policy holder
                Yes to parked in a garage
                You own vehicle and do not make any payments
                Vehicle was purchased brand new
                You have owned vehicle for 3 months or more
            Add Driver page: 
                Uncheck all drivers except for the policy holder
            Driver Info page: 
                marital status: single
                age first licensed: 17 or older
                No to driver improvement course
                Yes to college graduate
                No to moved in the last two years
                No to violation history
            Driver Assignment page:
                Vehicle used for either "To drive to school or work" or "To drive to multiple locations for work"
                Calculate estimated annual milage to 12,000 miles or less
            Driver History page:
                Yes to having insurance in last 30 days
                Allstate insurance for 7 years
                Expiration date should be at least a few weeks from todays date to avoid QNB
                No to renters insurance