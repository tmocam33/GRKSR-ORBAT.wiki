```mermaid
graph TD
    %% Top Level Command
    CMD["បញ្ជាការដ្ឋាន<br>កងរាជអាវុធហត្ថខេត្តសៀមរាប"] --> COS["សេនាធិការដ្ឋាន"]

    %% Third Level Offices
    COS --> SEC["លេខាធិការដ្ឋាន"]
    COS --> FIN["ការិយាល័យ<br>ហិរញ្ញវត្ថុ"]
    COS --> INS["ការិយាល័យ<br>អធិការកិច្ច"]

    %% Fourth Level Departments (Munti)
    COS --> M1["មន្ទីរកសាងកម្លាំង"]
    COS --> M2["មន្ទីរស្រាវជ្រាវព័ត៌មាន<br>សន្តិសុខ"]
    COS --> M3["មន្ទីរផែនការប្រតិបត្តិ<br>ការនិងហ្វឹកហ្វឺន"]
    COS --> M4["មន្ទីរស្រាវជ្រាវនិង<br>បង្ក្រាបបទល្មើស"]
    COS --> M5["មន្ទីរទំនាក់ទំនង<br>កិច្ចការសាធារណៈ"]
    COS --> M6["មន្ទីរភស្តុភារ"]
    COS --> M7["មន្ទីរសម្ភារបច្ចេកទេស"]

    %% Fifth Level Units / Bases
    COS --> U1["អង្គភាពជំនាញ"]
    COS --> U2["មូលដ្ឋាន<br>កងរាជអាវុធហត្ថ<br>ក្រុង-ស្រុក"]
    COS --> U3["កងរាជអាវុធហត្ថ<br>ចល័ត"]

    %% Styling 
    classDef default fill:#1a1a1a,stroke:#333,stroke-width:1px,color:#fff,font-family:sans-serif;

    %% --- INTERACTIVE LINKS ---
    %% Syntax: click NodeID "URL" "Tooltip text (optional)"

    %% Command & Staff
    click CMD "./command.md" "បញ្ជាការដ្ឋាន (Command)"
    click COS "./chief-of-staff.md" "សេនាធិការដ្ឋាន (Chief of Staff)"

    %% Offices
    click SEC "./secretariat.md" "លេខាធិការដ្ឋាន (Secretariat)"
    click FIN "./finance.md" "ការិយាល័យហិរញ្ញវត្ថុ (Finance)"
    click INS "./inspection.md" "ការិយាល័យអធិការកិច្ច (Inspection)"

    %% Departments
    click M1 "./personnel.md" "មន្ទីរកសាងកម្លាំង (Personnel/Force Building)"
    click M2 "./intelligence.md" "មន្ទីរស្រាវជ្រាវព័ត៌មានសន្តិសុខ (Information & Security)"
    click M3 "./operations.md" "មន្ទីរផែនការប្រតិបត្តិការនិងហ្វឹកហ្វឺន (Operations & Training)"
    click M4 "./crime.md" "មន្ទីរស្រាវជ្រាវនិងបង្ក្រាបបទល្មើស (Crime Investigation)"
    click M5 "./public-affairs.md" "មន្ទីរទំនាក់ទំនងកិច្ចការសាធារណៈ (Public Affairs)"
    click M6 "./logistics.md" "មន្ទីរភស្តុភារ (Logistics)"
    click M7 "./technical.md" "មន្ទីរសម្ភារបច្ចេកទេស (Technical Equipment)"

    %% Units/Bases
    click U1 "./special-units.md" "អង្គភាពជំនាញ (Specialized Units)"
    click U2 "./local-bases.md" "មូលដ្ឋានក្រុង-ស្រុក (City/District Bases)"
    click U3 "./mobile-units.md" "កងចល័ត (Mobile Units)"