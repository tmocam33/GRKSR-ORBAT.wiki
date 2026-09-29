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

    %% Styling to match the black boxes and white text from ORBAT.png
    classDef default fill:#1a1a1a,stroke:#333,stroke-width:1px,color:#fff,font-family:sans-serif;
