# Part 280. Arkansas Centerline File Standard

## 15 CAR § 280-101. Street — Meaning



15 CAR § 280-101. Street — Meaning.

For the purposes of this part, street (centerline) shall refer to any bypass, interstate, cove, road, route, or other means that typically supports automotive transportation.

 .csB8057D8B{text-align:left;text-indent:0pt;margin:0pt 0pt 0pt 0pt;line-height:1.65} .cs78BBE004{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:bold;font-style:normal;} .cs376EEBC6{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:normal;font-style:normal;}   15 CAR &sect; 280-101. Street &mdash; Meaning.  For the purposes of this part, street (centerline) shall refer to any bypass, interstate, cove, road, route, or other means that typically supports automotive transportation.


Arkansas Code § 15-21-504

## 15 CAR § 280-102. Introduction



15 CAR § 280-102. Introduction.

(a)(1) The Arkansas State Land Information Board, now the Arkansas Geographic Information Systems Board, developed this document in order to support the legislative initiatives to establish the Arkansas Spatial Data Infrastructure, Arkansas Code § 15-21-501 et seq.

(2) Spatial data layers are often stored digitally and accessed through a relational database management system (RDBMS).

(3) Although the centerline file is a component of the Arkansas Spatial Data Infrastructure, the way in which people format and maintain it can differ.

(4)(A) People often disagree on the way a particular spatial data layer structure should be organized.

(B) This can pose problems in terms of sharing, locating, and extracting spatial data information.

(5) It is intended that these standards will benefit the Geographic Information Systems (GIS) user communities in numerous ways, including but not limited to:

(A) The National Map Program;

(B) The TIGER Modernization Program;

(C) E-911 applications;

(D) Routing services; and

(E) Location dependent services.

(b) The following standards in this part specifically speak to methodologies for creating a seamless statewide Arkansas Centerline File with address ranges that are shareable, are geocodable, and have a horizontal accuracy better than ten meters (10 m).

 .csB8057D8B{text-align:left;text-indent:0pt;margin:0pt 0pt 0pt 0pt;line-height:1.65} .cs78BBE004{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:bold;font-style:normal;} .cs376EEBC6{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:normal;font-style:normal;}   15 CAR &sect; 280-102. Introduction. (a)(1) The Arkansas State Land Information Board, now the Arkansas Geographic Information Systems Board, developed this document in order to support the legislative initiatives to establish the Arkansas Spatial Data Infrastructure, Arkansas Code &sect; 15-21-501 et seq.  (2) Spatial data layers are often stored digitally and accessed through a relational database management system (RDBMS).  (3) Although the centerline file is a component of the Arkansas Spatial Data Infrastructure, the way in which people format and maintain it can differ.  (4)(A) People often disagree on the way a particular spatial data layer structure should be organized.  (B) This can pose problems in terms of sharing, locating, and extracting spatial data information.  (5) It is intended that these standards will benefit the Geographic Information Systems (GIS) user communities in numerous ways, including but not limited to:  (A) The National Map Program;  (B) The TIGER Modernization Program;  (C) E-911 applications;  (D) Routing services; and  (E) Location dependent services. (b) The following standards in this part specifically speak to methodologies for creating a seamless statewide Arkansas Centerline File with address ranges that are shareable, are geocodable, and have a horizontal accuracy better than ten meters (10 m).

This section, as promulgated prior to codification into the Code of Arkansas Rules, contained a footnote to 15 CAR § 280-102(a)(5)(A) as follows: "National Map Program - The U.S. Geological Survey (USGS) is committed to realigning and reinvigorating its topographic mapping activities to put truly current information into the hands of our customers, in a cost-effective way. Our vision is that, by working with partners, we will ensure that the Nation has access to and use of current, accurate, and nationally consistent base geographic information, including digital data and derived topographic maps. Our vision is documented in a report, The National Map http://nationalmap.usgs.gov/". This section, as promulgated prior to codification into the Code of Arkansas Rules, contained a footnote to 15 CAR § 280-102(a)(5)(B) as follows: "TIGER Modernization Program - The U.S. Census Bureau (Census Bureau) intends to issue a solicitation for full and open competition for services in support of the MAF/TIGER Modernization Program. The selected contractor will be expected to provide services for the MAF/TIGER Modernization strategic program objective number 1- Improve Address/Street Location Accuracy; Implement Automated Change Detection. The scope of the solicitation is addressed in the accompanying draft "Statement of Objectives" (SOO). The approach in fulfilling the Census Bureau's requirement will involve an acquisition process that is best explained in terms of the order events. http://www.census.gov/geo/mod/SOODraft2.pdf".

Arkansas Code § 15-21-504

## 15 CAR § 280-103. Background



15 CAR § 280-103. Background.

(a) The Arkansas State Land Information Board was created by the General Assembly in Acts 1997, No. 914, and is responsible for:

(1) Identifying problems and solutions in implementing a spatial data repository;

(2) Developing and coordinating a schedule for state spatial data projects;

(3) Recommending methods of financing for state spatial data projects;

(4) Providing educational programs that are focused on spatial data technologies;

(5) Coordinating collaborative projects; and

(6) Establishing spatial data standards, see Arkansas Code § 15-21-504(f)(1).

(b)(1) Acts 2009, No. 244, renamed the Arkansas State Land Information Board the Arkansas Geographic Information Systems Board.

(2) Arkansas Code § 15-21-501 et seq., An Act to Amend the Arkansas Code to Create the Arkansas Geographic Information Systems Office and Establish the Arkansas Spatial Data Infrastructure, and For Other Purposes, see Acts 2001, No. 250, establishes these Arkansas State Land Information Board principles:

(A) Validity, consistency, comprehensiveness, availability, and currentness of data are essential components of all automated land information systems;

(B) Coordination with federal, state, regional, county, and municipal agencies, state universities and colleges, private firms, and others who require the same spatial data will reduce duplication of efforts and expense; and

(C) Creation of new data in an accurate and usable format in accordance with the states shared technology architecture will ensure availability across state agencies.

 .csB8057D8B{text-align:left;text-indent:0pt;margin:0pt 0pt 0pt 0pt;line-height:1.65} .cs78BBE004{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:bold;font-style:normal;} .cs376EEBC6{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:normal;font-style:normal;}   15 CAR &sect; 280-103. Background. (a) The Arkansas State Land Information Board was created by the General Assembly in Acts 1997, No. 914, and is responsible for: (1) Identifying problems and solutions in implementing a spatial data repository; (2) Developing and coordinating a schedule for state spatial data projects; (3) Recommending methods of financing for state spatial data projects; (4) Providing educational programs that are focused on spatial data technologies; (5) Coordinating collaborative projects; and (6) Establishing spatial data standards, see Arkansas Code &sect; 15-21-504(f)(1). (b)(1) Acts 2009, No. 244, renamed the Arkansas State Land Information Board the Arkansas Geographic Information Systems Board. (2) Arkansas Code &sect; 15-21-501 et seq., An Act to Amend the Arkansas Code to Create the Arkansas Geographic Information Systems Office and Establish the Arkansas Spatial Data Infrastructure, and For Other Purposes, see Acts 2001, No. 250, establishes these Arkansas State Land Information Board principles: (A) Validity, consistency, comprehensiveness, availability, and currentness of data are essential components of all automated land information systems; (B) Coordination with federal, state, regional, county, and municipal agencies, state universities and colleges, private firms, and others who require the same spatial data will reduce duplication of efforts and expense; and (C) Creation of new data in an accurate and usable format in accordance with the states shared technology architecture will ensure availability across state agencies.


Arkansas Code § 15-21-504

## 15 CAR § 280-104. Purpose



15 CAR § 280-104. Purpose.

(a)(1) This standard is intended to make centerline files more uniform and horizontally accurate.

(2) This will facilitate the sharing of a statewide seamless centerline spatial data layer.

(3) Adhering to these standards will ensure the usability of the spatial data theme and its attributes by multiple entities.

(4) This standard will ensure a consistent manner in which the centerline and/or attributes are collected.

(5) This will enable the data to be merged seamlessly and transferable regardless of creator or jurisdictional boundaries.

(6) All data used in the creation of the Arkansas Centerline File shall meet these standards.

(b) Note.

(1)(A) Throughout the remainder of this document, “ACF” shall refer to Arkansas Centerline File.

(B) This includes the vector spatial data layer and its attributes.

(2)(A) The ACF shall be composed of centerline files created from multiple sources and/or entities.

(B) Centerline shall include all clearly defined passages through which a standard vehicle may travel as well as driveways:

(i) Extending more than five hundred feet (500’); and/or

(ii) Containing two (2) or more addressed structures.

 .csB8057D8B{text-align:left;text-indent:0pt;margin:0pt 0pt 0pt 0pt;line-height:1.65} .cs78BBE004{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:bold;font-style:normal;} .cs376EEBC6{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:normal;font-style:normal;}   15 CAR &sect; 280-104. Purpose. (a)(1) This standard is intended to make centerline files more uniform and horizontally accurate.  (2) This will facilitate the sharing of a statewide seamless centerline spatial data layer. (3) Adhering to these standards will ensure the usability of the spatial data theme and its attributes by multiple entities.  (4) This standard will ensure a consistent manner in which the centerline and/or attributes are collected.  (5) This will enable the data to be merged seamlessly and transferable regardless of creator or jurisdictional boundaries.  (6) All data used in the creation of the Arkansas Centerline File shall meet these standards. (b) Note.  (1)(A) Throughout the remainder of this document, &ldquo;ACF&rdquo; shall refer to Arkansas Centerline File.  (B) This includes the vector spatial data layer and its attributes.  (2)(A) The ACF shall be composed of centerline files created from multiple sources and/or entities.  (B) Centerline shall include all clearly defined passages through which a standard vehicle may travel as well as driveways: (i) Extending more than five hundred feet (500&rsquo;); and/or  (ii) Containing two (2) or more addressed structures.


Arkansas Code § 15-21-504

## 15 CAR § 280-106. Technical practices for creating ACF vector layer geometry



15 CAR § 280-106. Technical practices for creating ACF vector layer geometry.

(a) ACF feature type.

(1) Vector lines shall be used to represent centerlines.

(2) The ACF shall seamlessly match across jurisdiction boundaries, i.e., cities, counties, etc.

(3) Address ranges shall be organized along the linear feature to support address geocoding.

(4) The address ranges shall be stored within the centerline attribute table of the geospatial dataset.

(b) Topology.

(1) The centerline file shall be processed using appropriate GIS procedures to create and maintain accurate topology, if intended for incorporation into the ACF program.

(2) In order to eliminate common dangle and intersect topological errors, care should be taken while digitizing to snap the endpoints of line centerline segments to endpoints of other line segments.

(3) At a minimum, the following topology rules should be adhered to:

Topology rule | Rule description | Examples

Topology rule

Rule description

Examples

Must Not Overlap | Requires that lines not overlap with lines in the same feature class (or subtype). This rule is used where line segments should not be duplicated, for example, in a stream feature class. Lines can cross or intersect but cannot share segments. | 

Must Not Overlap

Requires that lines not overlap with lines in the same feature class (or subtype). This rule is used where line segments should not be duplicated, for example, in a stream feature class. Lines can cross or intersect but cannot share segments.

Must Not Intersect | Requires that line features from the same feature class (or subtype) not cross or overlap each other. Lines can share endpoints. This rule is used in cases where the intersection of lines should only occur at endpoints, such as street segments and intersections. Exception would be a grade separated intersection of two streets at an overpass or underpass. | 

Must Not Intersect

Requires that line features from the same feature class (or subtype) not cross or overlap each other. Lines can share endpoints. This rule is used in cases where the intersection of lines should only occur at endpoints, such as street segments and intersections. Exception would be a grade separated intersection of two streets at an overpass or underpass.

Must Not Have Dangles | Requires that a line feature must touch lines from the same feature class (or subtype) at both endpoints. An endpoint that is not connected to another line is called a dangle. This rule is used when line features must form closed loops, such as when they are defining the boundaries of polygon features. It may also be used in cases where lines typically connect to other lines, as with streets. In this case, exceptions can be used where the rule is occasionally violated, as with cul-de-sac or dead-end street segments. | 

Must Not Have Dangles

Requires that a line feature must touch lines from the same feature class (or subtype) at both endpoints. An endpoint that is not connected to another line is called a dangle. This rule is used when line features must form closed loops, such as when they are defining the boundaries of polygon features. It may also be used in cases where lines typically connect to other lines, as with streets. In this case, exceptions can be used where the rule is occasionally violated, as with cul-de-sac or

dead-end street segments.

Must Not Intersect Or Touch Interior | Requires that a line in one feature class (or subtype) must only touch other lines of the same feature class (or subtype) at endpoints. Any line segment in which features overlap or any intersection not at an endpoint is an error. This rule is useful where lines must only be connected at endpoints, such as in the case of lot lines, which must split (only connect to the endpoints of) back lot lines and cannot overlap each other. | 

Must Not Intersect Or Touch Interior

Requires that a line in one feature class (or subtype) must only touch other lines of the same feature class (or subtype) at endpoints. Any line segment in which features overlap or any intersection not at an endpoint is an error. This rule is useful where lines must only be connected at endpoints, such as in the case of lot lines, which must split (only connect to the endpoints of) back lot lines and cannot

overlap each other.

Must Not Self Overlap | Requires that line features not overlap themselves. They can cross or touch themselves but must not have coincident segments. This rule is useful for features, such as streets, where segments might touch in a loop but where the same street should not follow the same course twice. | The individual line feature overlaps itself, with the error indicated by the coral line.

Must Not Self Overlap

Requires that line features not overlap themselves. They can cross or touch themselves but must not have coincident segments. This rule is useful for features, such as streets, where segments might touch in a loop but where the same street should not follow the same course twice.

The individual line feature overlaps itself, with the error indicated by the coral line.

Must Not Self Intersect | Requires that line features not cross or overlap themselves. This rule is useful for lines, such as contour lines, that cannot cross themselves. | 

Must Not Self Intersect

Requires that line features not cross or overlap themselves. This rule is useful for lines, such as contour lines, that cannot cross themselves.

Must Be Single Part | Requires that lines have only one part. This rule is useful where line features, such as highways, may not have multiple parts. | Multipart lines are created from a single sketch.

Must Be Single Part

Requires that lines have only one part. This rule is useful where line features, such as highways, may not have multiple parts.

Multipart lines are created from a single sketch.

*Topology rules excerpted from http://resources.esri.com.

(c) Inclusion of specific geometric elements.

(1) In order to support the development and ongoing maintenance of the public roads linear referencing system, otherwise known as the All Roads Network of Linear Referenced Data (ARNOLD), see http://www.fhwa.dot.gov/policyinformation/hpms/arnold.cfm, geometric elements representing particular road design types should be digitized in the ACF vector layer.

(2) Practices for digitizing these elements can be found in subsection (d) of this section:

(A) Dual carriageway routes;

(B) Single carriageway;

(C) Connector segments;

(D) Traffic circles;

(E) Grade separated access ramps;

(F) At-grade access ramps;

(G) Frontage roads; and

(H) Highway facilities.

(d) Digitizing.

(1) Centerline files intended for incorporation into the ACF program may be produced utilizing heads-up digitizing techniques.

(2) Heads-up digitizing methodologies used may include, but are not limited to:

(A) Point mode;

(B) Stream mode;

(C) Spaghetti mode; or

(D) Increment mode.

(3) Heads-up digitizing should be performed utilizing the following standards:

(A) Capture scale should be one to one thousand two hundred (1:1,200);

(B) Projection – UTM Zone 15;

(C) Datum – North American Datum 1983 (NAD83);

(D) Units – Meters; and

(E)(i) (a) Source.

(b) At a minimum, the second Generation Digital Ortho Quarter Quadrangles (DOQQs) that have verified horizontal accuracies should be used.

(ii) However, the best available imagery should always be used given that many jurisdictions have acquired their own aerial imagery since the acquisition of the state DOQQs mentioned above.

(4)(A) Best practices should always be adhered to when digitizing features in the ACF vector layer.

(B) These shall include, but may not be limited to the following:

(i) (a) All linear road features representing public or private roads that have been given a name and left/right range values for addressing purposes should be properly segmented into individual features at intersections representing traffic transportation decision points and snapped to endpoints to ensure proper topology.

(b) If an existing road feature is split to create proper segmentation, the left and right addresses ranges should be recalculated to reflect the change in geometry.

(c) The exceptions to this would be but are not limited to:

(1) Where the local jurisdiction digitizes driveways for location purposes and does not name or range them for addressing; and

(2)(A) Where two (2) road centerline features intersect and do not represent a transportation decision point, e.g., an overpass or underpass where direct travel between the roads is not possible.

(B) Centerlines should not split (segmented) at these locations;

(ii) (a) When digitizing curves, utilize the minimum number of vertices that will accurately represent the true shape of the road.

(b) However, use of arc/node, Bezier curve, or tangent curve tools is not recommended due to the excessive number of vertices the tools create;

(iii) (a) For single carriageway roads, the actual centerline of the traversable lanes should be digitized.

(b) This also applies to:

(1) Connector segments;

(2) Grade separated access ramps;

(3) At-grade access ramps;

(4) Traffic circles;

(5) Frontage roads; and

(6) Highway facilities.

(c) Single carriageway roads should be digitized in the direction of increasing address range values as prescribed by the local addressing authority.

(d) All one-way access ramps should be digitized in the direction of vehicular travel; and

(iv) (a) For dual carriageway roads, separate linear features should be digitized along the actual centerline of each set of traversable lanes separated by the positive barrier or median.

(b) All access ramps should be included.

(c) Centerlines should be digitized in the direction of travel and left/right range values created in such a way to enable proper geocoding in the antilog direction.

(e) Edge matching.

(1) Where roads cross political boundaries, e.g., city, county, or state boundary, the linear centerline feature shall be snapped to the edge of the applicable boundary and properly segmented.

(2) The city, county, and state boundaries maintained by the Arkansas Department of Transportation and the Arkansas Geographic Information Systems Office and available via gis.arkansas.gov should be used as the geometric features to which the road segments are snapped.

(3) Where a road centerline is coincident with a political boundary and different jurisdictions are on each side, e.g., a city and a county, a single centerline feature should be used and differences in naming and addressing practices attributable to the different jurisdictions should be accounted for by using the alternate fields.

(f) Global Navigation Satellite System (GNSS). Centerline files intended for incorporation into the ACF program may be produced utilizing current accepted standards for GNSS data collection.

 .csB8057D8B{text-align:left;text-indent:0pt;margin:0pt 0pt 0pt 0pt;line-height:1.65} .cs78BBE004{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:bold;font-style:normal;} .cs376EEBC6{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:normal;font-style:normal;} .cs68FE4AAA{} .cs5A386679{width:81.75pt;padding:0pt 0pt 0pt 0pt;background-color:#E2E2E2;border-top:2.2pt #000000 solid;border-right:1pt #000000 solid;border-bottom:1pt #000000 solid;border-left:1pt #000000 solid} .cs3020E5B5{width:254.95pt;padding:0pt 0pt 0pt 0pt;background-color:#E2E2E2;border-top:2.2pt #000000 solid;border-right:1pt #000000 solid;border-bottom:1pt #000000 solid;border-left:1pt #000000 solid} .csCA19F8E3{width:130.3pt;padding:0pt 0pt 0pt 0pt;background-color:#E2E2E2;border-top:2.2pt #000000 solid;border-right:1pt #000000 solid;border-bottom:1pt #000000 solid;border-left:1pt #000000 solid} .cs31800677{width:81.75pt;padding:0pt 0pt 0pt 0pt;border-top:1pt #000000 solid;border-right:1pt #000000 solid;border-bottom:1pt #000000 solid;border-left:1pt #000000 solid} .cs343B7E02{width:254.95pt;padding:0pt 0pt 0pt 0pt;border-top:1pt #000000 solid;border-right:1pt #000000 solid;border-bottom:1pt #000000 solid;border-left:1pt #000000 solid} .cs56FFD6B3{width:130.3pt;padding:0pt 0pt 0pt 0pt;border-top:1pt #000000 solid;border-right:1pt #000000 solid;border-bottom:1pt #000000 solid;border-left:1pt #000000 solid} .cs1880ACF3{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:normal;font-style:italic;} .cs9627CD68{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:normal;font-style:italic;text-decoration: none;}   15 CAR &sect; 280-106. Technical practices for creating ACF vector layer geometry. (a) ACF feature type. (1) Vector lines shall be used to represent centerlines.  (2) The ACF shall seamlessly match across jurisdiction boundaries, i.e., cities, counties, etc.  (3) Address ranges shall be organized along the linear feature to support address geocoding.  (4) The address ranges shall be stored within the centerline attribute table of the geospatial dataset. (b) Topology. (1) The centerline file shall be processed using appropriate GIS procedures to create and maintain accurate topology, if intended for incorporation into the ACF program.  (2) In order to eliminate common dangle and intersect topological errors, care should be taken while digitizing to snap the endpoints of line centerline segments to endpoints of other line segments.  (3) At a minimum, the following topology rules should be adhered to:&nbsp;  Topology ruleRule descriptionExamples  Must Not OverlapRequires that lines not overlap with lines in the same feature class (or subtype). This rule is used where line segments should not be duplicated, for example, in a stream feature class. Lines can cross or intersect but cannot share segments.<img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAMCAgMCAgMDAwMEAwMEBQgFBQQEBQoHBwYIDAoMDAsKCwsNDhIQDQ4RDgsLEBYQERMUFRUVDA8XGBYUGBIUFRT/2wBDAQMEBAUEBQkFBQkUDQsNFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBT/wAARCABwAJADASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD9U6KKKACiiigDPvUme2cW7rHcFPkkdd6CuY+F3i6bxz4H0nWp4I7e5uY5PMjjPyB0kMf9K7KX7grzT9m//ki+g/8Abx/6USVf2C/sHqFFFFQQFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFAEUv3BXmn7N//JF9B/7eP/SiSvS5fuCvL/gGPsHgq90MnzBoOqXmnfaD/wAt/wB4ZPM/2P8AWdKv7Bf2D1WiiioICiiigAooooAKKKKACiiigAooooAKKKKACiiigCKX7grzP4Hf8z7/ANjZqH/tOvTJfuCvM/gd/wAz7/2Nmof+06r7Jf2D1GiiipICiiigAooooAKKKKACiiigAooooA5Hxi/iv7LbjwrHpJufMzI+rPJ5ez28vmub2/GH/qSf/JyvUOKOKvnNOc8v2/GH/qSf/Jyjb8Yf+pJ/8nK9Q4o4o5w5zy4v8YR/0Jf/AJN1xGjad8V/Bk2sxWGi6TqX2+/k1GS4Mnyb5OuwGSOvoXOf4v0pQSP4v0qZpTRUK/J9g8R/4ST41f8AQraX/wB/Iv8A5Io/4ST41f8AQraX/wB/Iv8A5Ir2jdRuqPZnT9ch/wA+ofj/AJni/wDwknxq/wChW0v/AL+Rf/JFH/CSfGr/AKFbS/8Av5F/8kV7Ruo3UezD65D/AJ9Q/H/M8X/4ST41f9Ctpf8A38i/+SKP+Ek+NX/QraX/AN/Iv/kivaN1G6j2YfXIf8+ofj/meF6t42+L2j6Zc3114a0iO2tY5J5H8wfJGgz/AM/HpWvoOr/FjXdFstQto/B8dteW8dzGJPte/wCcb67r4kfL8NvFYJ/5hd5/6Kek+Ghz8NvCgB5/su0/9FJVQ9ymZTrKcP4Zze34w/8AUk/+TlG34w/9ST/5OV6hxRxV85jznl+34w/9ST/5OVLYr8Uvt1r/AGj/AMIn9j86P7T9k+1+b5f8fl57+ma9L4o4o5w5x1FFFQZhRRRQAUUUUAFFFFABRRRQAUUUUAcl8UP+Sd+Kf+wVc/8Aop6Phl/yTXwr/wBguz/9FJR8UP8Aknfin/sFXP8A6Kej4X/8k78Lf9gq2/8ARSVp9g0+wdbRRRWZmFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFAEUn3BXmn7N/wDyRfQf+3j/ANKJK9Lk+4K80/Zv/wCSL6D/ANvH/pRJV/YLX8M9QoooqCAooooAKKKKACiiigAooooAKKKKACiiigAooooArz9K83/Zv/5IvoP/AG8f+lElely/cFc14H8IWngfwzZaLZSzSW1v5gjknOZPnkMh/mav7Bf2DqqKKKggKKKKAP/Z" width="143" height="112" alt="" style="border-width:0px;" />  Must Not IntersectRequires that line features from the same feature class (or subtype) not cross or overlap each other. Lines can share endpoints. This rule is used in cases where the intersection of lines should only occur at endpoints, such as street segments and intersections. Exception would be a grade separated intersection of two streets at an overpass or underpass.<img src="data:image/jpeg;base64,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" width="134" height="77" alt="" style="border-width:0px;" />  Must Not Have DanglesRequires that a line feature must touch lines from the same feature class (or subtype) at both endpoints. An endpoint that is not connected to another line is called a dangle. This rule is used when line features must form closed loops, such as when they are defining the boundaries of polygon features. It may also be used in cases where lines typically connect to other lines, as with streets. In this case, exceptions can be used where the rule is occasionally violated, as with cul-de-sac ordead-end street segments.<img src="data:image/jpeg;base64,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" width="159" height="75" alt="" style="border-width:0px;" />  Must Not Intersect Or Touch InteriorRequires that a line in one feature class (or subtype) must only touch other lines of the same feature class (or subtype) at endpoints. Any line segment in which features overlap or any intersection not at an endpoint is an error. This rule is useful where lines must only be connected at endpoints, such as in the case of lot lines, which must split (only connect to the endpoints of) back lot lines and cannotoverlap each other.<img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAMCAgMCAgMDAwMEAwMEBQgFBQQEBQoHBwYIDAoMDAsKCwsNDhIQDQ4RDgsLEBYQERMUFRUVDA8XGBYUGBIUFRT/2wBDAQMEBAUEBQkFBQkUDQsNFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBT/wAARCABMAKcDASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD9U6KKKACiiigAooooAKKKKACiiigDmPDfjLSfF/8Aag0q7+0nTL+TTrvCOnl3Ef8ArE59K6UDNeK/s2/81R/7HjVP/ade1dqqp7hpPQdRRRUmYUUUUAFFFFABRRRQAUUUUANBxRxXMeMj4i/4R69/4RT+zf7c/d/Z/wC1vM+zffG/zNnz/cz074rzst+0D/1Tf/yoVXIpGnIe18UcV4rv/aC9fhv/AOVCjf8AtBevw3/8qFVyByHtXFHFeK7/ANoL1+G//lQo3/tBevw3/wDKhRyByHtXFHFeK7/2gvX4b/8AlQo3/tBevw3/APKhRyByHsqjaqjvTZG2AmvGy37QO7n/AIVvn/uIVyXxQb4u/wDCE6gPFH/CF/2EfL8/+yftf2jPmR+X5fmfJnfj9KUo8sS6ND2lSnTOt/ZrYY+KGOv/AAnGqY/8h17ONx6jP418D+Gvtw8S6Z/Zfkf2p9rj+yfbM+X5nmfu/Mxz5dfSEa/tA44Pw4/H7fUU6irr2h6eZ5b9SqW9pc9s4o4rxXf+0F6/Df8A8qFG/wDaC9fhv/5UK05DyeQ9q4o4rxXf+0F6/Df/AMqFG/8AaC9fhv8A+VCjkDkPauKOK8V3/tBevw3/APKhRv8A2gvX4b/+VCjkDkPauKOK8V3/ALQXr8N//KhRv/aC9fhv/wCVCjkDkPaaK818An4n/wBszf8ACa/8Ip/Zn2b93/wj/wBo8/zf3eP9Zxs/1nv0oo5Qsem0UUVmZhRRRQAUUUUAFFFFABWdqWl2ms2ctlfWsd5bSD54riPzI3rRooA+d/hZ4b0o/Hr4p2/9n2pt9Kk0h7GM28ey032xc+WMfJz6V9CH7grxX4YL/wAZE/Gr2Oi/+kcle2HoK0rM3rT5x1FFFZmAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQB4j8Lv+TiPjV9dF/9I5K9tHSvEvhd/wAnEfGr66L/AOkcle2jpWtX4kaVBaKKKyMwooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigDxH4YD/jIn41fXRf/AEjevbP4axLHQdOtdav7y3sbe3vboRG5uoolWW42D5PMbGWxnjNbg6Vc3zGk2LRRRUGYUUUUAFFFFABRRRQAUUUUAf/Z" width="157" height="71" alt="" style="border-width:0px;" />  Must Not Self OverlapRequires that line features not overlap themselves. They can cross or touch themselves but must not have coincident segments. This rule is useful for features, such as streets, where segments might touch in a loop but where the same street should not follow the same course twice.<img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAMCAgMCAgMDAwMEAwMEBQgFBQQEBQoHBwYIDAoMDAsKCwsNDhIQDQ4RDgsLEBYQERMUFRUVDA8XGBYUGBIUFRT/2wBDAQMEBAUEBQkFBQkUDQsNFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBT/wAARCAAwAGADASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD9UKK8r8aftHfD34e62+j+IPEUdjqscfmSW8dvPcbB6v5cZ/Wsb/hsj4R/9DZ/5TLz/wCNVXsKn/Psv2cz2zJ9KMn0rxL/AIbI+EX/AENn/lMvP/jVH/DZHwi/6Gz/AMpl5/8AGqv6vU/kY/ZzPbQv+z+tLXjmmftY/C3WZ/IsfEj3Mnoun3f/AMarZP7QfgQdNY/8lbj/AON1lP3PjLhha8/gps9J4/u/rRx/d/WvOP8AhoXwL/0Gv/JS4/8AjdH/AA0L4F/6DX/kpcf/ABus+eHcv6niP+fb+5no+T6UZPpXnH/DQngP/oM/+Stx/wDG6P8AhoTwH/0Gf/JW4/8AjdP2kA+q1/8An2z0jGe2aaVX+7+tecj9oHwGf+Y3j/t0uP8A43Xd2t5DfQJPbyLLBIu9HTo9HOc9SjUp/HA0KbsFOoqyRuwUbBTqKAPCP2moUlT4ZwuqSxS+N9OikiP8aP5lelp8NPC2P+Rb0j/wAj/wrzv9p3j/AIVT/wBj3pf/ALUr2xDuFXJ/u4G7nNQRyn/Cs/Cn/Qs6T/4Ax/4Uf8Kz8Kf9CzpP/gDH/hXV7h/e/SjcP736ViZ+2qfznKf8Kz8Kf9CzpP8A4Ax/4Uf8Kz8Kf9CzpP8A4Ax/4V1e4f3v0o3D+9+lAe2qfznKr8NvC/fw1pH/AIAR/wCFdZjigYpelaMUpue4tFFFIkKKKKAPEP2nP+aU/wDY+aV/7Ur2sdK8d/aH0bUdbHw3FhY3l79k8Z6deXH2WDf5UUfmeZJJ6JgivYh0q5/AWSUUUVBAUUUUAFFFFAH/2Q==" width="96" height="47" alt="" style="border-width:0px;" />The individual line feature overlaps itself, with the error indicated by the coral line.  Must Not Self IntersectRequires that line features not cross or overlap themselves. This rule is useful for lines, such as contour lines, that cannot cross themselves.<img src="data:image/jpeg;base64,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" width="120" height="88" alt="" style="border-width:0px;" />  Must Be Single PartRequires that lines have only one part. This rule is useful where line features, such as highways, may not have multiple parts.<img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAMCAgMCAgMDAwMEAwMEBQgFBQQEBQoHBwYIDAoMDAsKCwsNDhIQDQ4RDgsLEBYQERMUFRUVDA8XGBYUGBIUFRT/2wBDAQMEBAUEBQkFBQkUDQsNFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBT/wAARCAAoAHADASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD9U6KKKACiiigAooooAKKKKAMyDU7S5vbm1huoJbm2KedHHIPMj/36068Z8cfB+6uNe/4SPwpqX9g6w523CAFI7j951P8AX+/VDwh8b7jSL+DQPG9lPpWpf6sXUgAjf/bf9f3ifu+e1Z81viVjt+rc8Oek+byPdaKoW11b6hAk9u6TQSJvSRP46sTIpA3LuH1xWqscUk1ot/uJ6KKKQBRUW0LnC/rXkvijX/ilBrd5Ho/h3TLjTI3HkSyTjLpj08yOlJ2NKVOVTsj1+ivDv+Ek+Nn/AEK2l/8AfyL/AOSKP+Ek+Nn/AEK2l/8AfyL/AOSKjmOz6lL+eP8A4Ej3GivDf+Ek+NX/AEK2l/8AfyL/AOSKP+Ek+NX/AEK2l/8AfyL/AOSKOYPqU/54/wDgSPcqK8PPiD41jr4X0v8A77i/+SK3fBOqfEi+1jy/EuiWFlpfltiWKQeZvzx0kfinzEVMI4R5ueL/AO3ken4G3BrnvE3g7SfF+nfYtUtkvLUvv2kV0tFXvuccJTpv3HY+dn8J+Mvg3LFd+HLubxHoEcn73S3j/eCP5+ETseR88f8A37NeieAPi/oPjq3gjguY7LVPLy+nyt+8/wCAf3x9K9C2ZXFeXeOfgppXiq4N7Y/8SLWw/mR6haqc+Z6lOn/A+tZuLWzPS9vTxULYnSX8y/yPVKK8e+HF7450bX5fDviO1k1K28jzYNZiX92nby3c/f8Ar9/+deugcVotTz6sfZz5L3GhcfxfpS5x/F+lFFTUIjBLYj2n0/WjafT9aKK1uYcy/lQm6jdRRVWRHtfJCnBHyCjYMfOv60UUvIFNOHwos0UUVmdQ3qKaVz3ooqYN2JlFPcVUCjNKRiiinEJbXP/Z" width="113" height="40" alt="" style="border-width:0px;" />Multipart lines are created from a single sketch.  *Topology rules excerpted from http://resources.esri.com.&nbsp; (c) Inclusion of specific geometric elements. (1) In order to support the development and ongoing maintenance of the public roads linear referencing system, otherwise known as the All Roads Network of Linear Referenced Data (ARNOLD), see http://www.fhwa.dot.gov/policyinformation/hpms/arnold.cfm, geometric elements representing particular road design types should be digitized in the ACF vector layer.  (2) Practices for digitizing these elements can be found in subsection (d) of this section: (A) Dual carriageway routes; (B) Single carriageway; (C) Connector segments; (D) Traffic circles; (E) Grade separated access ramps; (F) At-grade access ramps; (G) Frontage roads; and (H) Highway facilities. (d) Digitizing. (1) Centerline files intended for incorporation into the ACF program may be produced utilizing heads-up digitizing techniques.  (2) Heads-up digitizing methodologies used may include, but are not limited to: (A) Point mode; (B) Stream mode; (C) Spaghetti mode; or  (D) Increment mode.  (3) Heads-up digitizing should be performed utilizing the following standards: (A) Capture scale should be one to one thousand two hundred (1:1,200); (B) Projection &ndash; UTM Zone 15; (C) Datum &ndash; North American Datum 1983 (NAD83); (D) Units &ndash; Meters; and (E)(i)(a) Source.  (b) At a minimum, the second Generation Digital Ortho Quarter Quadrangles (DOQQs) that have verified horizontal accuracies should be used.  (ii) However, the best available imagery should always be used given that many jurisdictions have acquired their own aerial imagery since the acquisition of the state DOQQs mentioned above. (4)(A) Best practices should always be adhered to when digitizing features in the ACF vector layer.  (B) These shall include, but may not be limited to the following: (i)(a) All linear road features representing public or private roads that have been given a name and left/right range values for addressing purposes should be properly segmented into individual features at intersections representing traffic transportation decision points and snapped to endpoints to ensure proper topology. (b) If an existing road feature is split to create proper segmentation, the left and right addresses ranges should be recalculated to reflect the change in geometry.  (c) The exceptions to this would be but are not limited to: (1) Where the local jurisdiction digitizes driveways for location purposes and does not name or range them for addressing; and  (2)(A) Where two (2) road centerline features intersect and do not represent a transportation decision point, e.g., an overpass or underpass where direct travel between the roads is not possible.  (B) Centerlines should not split (segmented) at these locations; (ii)(a) When digitizing curves, utilize the minimum number of vertices that will accurately represent the true shape of the road.  (b) However, use of arc/node, Bezier curve, or tangent curve tools is not recommended due to the excessive number of vertices the tools create; (iii)(a) For single carriageway roads, the actual centerline of the traversable lanes should be digitized.  (b) This also applies to: (1) Connector segments;  (2) Grade separated access ramps;  (3) At-grade access ramps; (4) Traffic circles; (5) Frontage roads; and  (6) Highway facilities.  (c) Single carriageway roads should be digitized in the direction of increasing address range values as prescribed by the local addressing authority.  (d) All one-way access ramps should be digitized in the direction of vehicular travel; and (iv)(a) For dual carriageway roads, separate linear features should be digitized along the actual centerline of each set of traversable lanes separated by the positive barrier or median.  (b) All access ramps should be included.   (c) Centerlines should be digitized in the direction of travel and left/right range values created in such a way to enable proper geocoding in the antilog direction. (e) Edge matching. (1) Where roads cross political boundaries, e.g., city, county, or state boundary, the linear centerline feature shall be snapped to the edge of the applicable boundary and properly segmented.  (2) The city, county, and state boundaries maintained by the Arkansas Department of Transportation and the Arkansas Geographic Information Systems Office and available via gis.arkansas.gov should be used as the geometric features to which the road segments are snapped.  (3) Where a road centerline is coincident with a political boundary and different jurisdictions are on each side, e.g., a city and a county, a single centerline feature should be used and differences in naming and addressing practices attributable to the different jurisdictions should be accounted for by using the alternate fields. (f) Global Navigation Satellite System (GNSS). Centerline files intended for incorporation into the ACF program may be produced utilizing current accepted standards for GNSS data collection.

"ACF" means Arkansas Centerline File.

Arkansas Code § 15-21-504

## 15 CAR § 280-107. Technical practices for creating ACF attributes



15 CAR § 280-107. Technical practices for creating ACF attributes.

(a) The following standards apply to the collection and maintenance of the centerline attributes that are intended for incorporation into the ACF program.

(b) Minimum standards for ACF attributes.

Table 1

Field Name | Length | Type | Alpha Case | Description

Field Name

Length

Type

Alpha Case

Description

PL_ADD_F |  | Long integer |  | Primary Left From Address number

PL_ADD_F

Long

integer

Primary Left From Address number

PL_ADD_T |  | Long integer |  | Primary Left To Address number

PL_ADD_T

Long

integer

Primary Left To Address number

PR_ADD_F |  | Long integer |  | Primary Right From Address number

PR_ADD_F

Long integer

Primary Right From Address number

PR_ADD_T |  | Long integer |  | Primary Right To Address number

PR_ADD_T

Long

integer

Primary Right To Address number

PRE_DIR | 2 | Text | Upper | Primary Directional Prefix

PRE_DIR

2

Text

Upper

Primary Directional Prefix

PRE_TYPE | 4 | Text | Proper | Primary Prefix Street Type

PRE_TYPE

4

Text

Proper

Primary Prefix Street Type

PSTR_NAM | 72 | Text | Proper | Primary Street Name

PSTR_NAM

72

Text

Proper

Primary Street Name

PSTR_TYPE | 4 | Text | Proper | Primary Suffix Street Type

PSTR_TYPE

4

Text

Proper

Primary Suffix Street Type

PSUF_DIR | 2 | Text | Upper | Primary Directional Suffix

PSUF_DIR

2

Text

Upper

Primary Directional Suffix

PSTR_FULNAM | 255 | Text | Proper | Stores the complete primary street name

PSTR_FULNAM

255

Text

Proper

Stores the complete primary street name

CITY_L | 30 | Text | Proper | Stores the USPS preferred last line city name

CITY_L

30

Text

Proper

Stores the USPS preferred last line city name

CITY_R | 30 | Text | Proper | Stores the USPS preferred last line city name

CITY_R

30

Text

Proper

Stores the USPS preferred last line city name

COMM_L | 30 | Text | Proper | Stores the e9-1-1 jurisdictional community

COMM_L

30

Text

Proper

Stores the e9-1-1

jurisdictional community

COMM_R | 30 | Text | Proper | Stores the e9-1-1 jurisdictional community

COMM_R

30

Text

Proper

Stores the e9-1-1

jurisdictional community

CN_R_FIPS | 3 | Text |  | County FIPS code Right

CN_R_FIPS

3

Text

County FIPS code Right

CN_L_FIPS | 3 | Text |  | County FIPS code Left

CN_L_FIPS

3

Text

County FIPS code Left

STATE_L | 2 | Text | Upper | State Left

STATE_L

2

Text

Upper

State Left

STATE_R | 2 | Text | Upper | State Right

STATE_R

2

Text

Upper

State Right

ZIP5_L | 5 | Text |  | Zip Code Left

ZIP5_L

5

Text

Zip Code Left

ZIP5_R | 5 | Text |  | Zip Code Left Right

ZIP5_R

5

Text

Zip Code Left Right

UNIQUE_ID |  | Long integer |  | Unique Identifier

UNIQUE_ID

Long

integer

Unique Identifier

META _ID | 20 | Text |  | Metadata Identifier

META _ID

20

Text

Metadata Identifier

ALTERNATE 1 |  |  |  | 

ALTERNATE 1

A1_LFADD |  | Long integer |  | Alternative 1 Left From Address number

A1_LFADD

Long

integer

Alternative 1 Left From Address number

A1_LTADD |  | Long integer |  | Alternative 1 Left To Address number

A1_LTADD

Long

integer

Alternative 1 Left To Address number

A1_RFADD |  | Long integer |  | Alternative 1 Right From Address number

A1_RFADD

Long

integer

Alternative 1 Right From Address number

A1_RTADD |  | Long integer |  | Alternative 1 Right To Address number

A1_RTADD

Long

integer

Alternative 1 Right To Address number

A1_PRTYP | 4 | Text | Proper | Alternative 1 Street Prefix Type

A1_PRTYP

4

Text

Proper

Alternative 1 Street Prefix

Type

A1_STR | 72 | Text | Proper | Alternative 1 Street Name

A1_STR

72

Text

Proper

Alternative 1 Street Name

A1_DRPR | 2 | Text | Upper | Alternative 1 Directional Prefix

A1_DRPR

2

Text

Upper

Alternative 1 Directional Prefix

A1_STYP | 4 | Text | Proper | Alternative 1 Street Type

A1_STYP

4

Text

Proper

Alternative 1 Street Type

A1_DRSF | 2 | Text | Upper | Alternative 1 Directional Suffix

A1_DRSF

2

Text

Upper

Alternative 1 Directional Suffix

A1_FULNAM | 255 | Text | Proper | Alternative 1 complete street name

A1_FULNAM

255

Text

Proper

Alternative 1 complete street

name

ALTERNATE 2 |  |  |  | 

ALTERNATE 2

A2_LFADD |  | Long integer |  | Alternative 2 Left From Address number

A2_LFADD

Long

integer

Alternative 2 Left From Address number

A2_LTADD |  | Long integer |  | Alternative 2 Left To Address number

A2_LTADD

Long

integer

Alternative 2 Left To Address number

A2_RFADD |  | Long integer |  | Alternative 2 Right From Address number

A2_RFADD

Long

integer

Alternative 2 Right From Address number

A2_RTADD |  | Long integer |  | Alternative 2 Right To Address number

A2_RTADD

Long

integer

Alternative 2 Right To Address number

A2_PRTYP | 4 | Text | Proper | Alternative 2 Street Prefix Type

A2_PRTYP

4

Text

Proper

Alternative 2 Street Prefix

Type

A2_STR | 72 | Text | Proper | Alternative 2 Street Name

A2_STR

72

Text

Proper

Alternative 2 Street Name

A2_DRPR | 2 | Text | Upper | Alternative 2 Directional Prefix

A2_DRPR

2

Text

Upper

Alternative 2 Directional Prefix

A2_STYP | 4 | Text | Proper | Alternative 2 Street Type

A2_STYP

4

Text

Proper

Alternative 2 Street Type

A2_DRSF | 2 | Text | Upper | Alternative 2 Directional Suffix

A2_DRSF

2

Text

Upper

Alternative 2 Directional Suffix

A2_FULNAM | 255 | Text | Proper | Alternative 2 complete street name

A2_FULNAM

255

Text

Proper

Alternative 2 complete street

name

ALTERNATE 3 |  |  |  | 

ALTERNATE 3

A3_LFADD |  | Long integer |  | Alternative 3 Left From Address number

A3_LFADD

Long

integer

Alternative 3 Left From Address number

A3_LTADD |  | Long integer |  | Alternative 3 Left To Address number

A3_LTADD

Long

integer

Alternative 3 Left To

Address number

A3_RFADD |  | Long integer |  | Alternative 3 Right From Address number

A3_RFADD

Long

integer

Alternative 3 Right From Address number

A3_RTADD |  | Long integer |  | Alternative 3 Right To Address number

A3_RTADD

Long

integer

Alternative 3 Right To Address number

A3_PRTYP | 4 | Text | Proper | Alternative 3 Street Prefix Type

A3_PRTYP

4

Text

Proper

Alternative 3 Street Prefix

Type

A3_STR | 72 | Text | Proper | Alternative 3 Street Name

A3_STR

72

Text

Proper

Alternative 3 Street Name

A3_DRPR | 2 | Text | Upper | Alternative 3 Directional Prefix

A3_DRPR

2

Text

Upper

Alternative 3 Directional Prefix

A3_STYP | 4 | Text | Proper | Alternative 3 Street Type

A3_STYP

4

Text

Proper

Alternative 3 Street Type

A3_DRSF | 2 | Text | Upper | Alternative 3 Directional Suffix

A3_DRSF

2

Text

Upper

Alternative 3 Directional Suffix

A3_FULNAM | 255 | Text | Proper | Alternative 2 complete street name

A3_FULNAM

255

Text

Proper

Alternative 2 complete street

name

RD_CLASS1 | 25 | Text | Upper | The entity by or through which a road is maintained. Acceptable values are “federal”, “state”, “county”, “municipal”, “private”, “levee road”, or “public”.

RD_CLASS1

25

Text

Upper

The entity by or through which a road is maintained. Acceptable values are “federal”, “state”, “county”, “municipal”, “private”,

“levee road”, or “public”.

RD_DESIGN2 | 25 | Text | Upper | Design characteristic of the road. Acceptable values are “dual carriageway”, “single carriageway”, “traffic circle”, “connector segment”, “grade- separated ramp”, “at- grade ramp”, “frontage road”, or “highway facility”

RD_DESIGN2

25

Text

Upper

Design characteristic of the road. Acceptable values are “dual carriageway”, “single carriageway”, “traffic circle”, “connector segment”, “grade- separated ramp”, “at- grade ramp”, “frontage road”, or “highway

facility”

RD_SURFTYP3 | 25 | Text | Upper | Road surface type. Recommended values are ‘paved’ or ‘unpaved’.

RD_SURFTYP3

25

Text

Upper

Road surface type.

Recommended values are ‘paved’ or ‘unpaved’.

LOG_DIRECT4 | 25 | Text | Upper | Indication of whether travel on a dual carriageway road is in the log or antilog direction. Acceptable values are “log” or “antilog”.

LOG_DIRECT4

25

Text

Upper

Indication of whether travel on a dual carriageway road is in the log or antilog direction. Acceptable values are “log” or “antilog”.

AH_Dist | 2 | Text |  | The number of the Department District in which the road is contained (1 – 10).

AH_Dist

2

Text

The number of the Department District in which the road is contained (1 – 10).

AH_County | 25 | Text |  | The Department assigned number of the county in which the road is contained (1 – 75).

AH_County

25

Text

The Department assigned number of the county in which the road is contained (1 – 75).

AH_Route | 100 | Text |  | The assigned official route number or name based on Department Road Inventory and official local road names.

AH_Route

100

Text

The assigned official route number or name based on Department Road Inventory and official local road names.

AH_Section | 3 | Text |  | Department assigned section number of each highway and local road.

AH_Section

3

Text

Department assigned section number of each highway and local road.

AH_BLM | 6 | Number |  | Department calculated begin log mile of each highway and local road segment.

AH_BLM

6

Number

Department calculated begin log mile of each highway and local road segment.

AH_ELM | 6 | Number |  | Department calculated end log mile of each highway and local road segment.

AH_ELM

6

Number

Department calculated end log mile of each highway and local road segment.

AH_Length | 6 | Number |  | Department calculated length of each highway and local road segment.

AH_Length

6

Number

Department calculated length of each highway and local road segment.

AH_Seg_Num | 5 | Number |  | Calculated segment number based on road direction.

AH_Seg_Num

5

Number

Calculated segment number based on road direction.

AH_Rev_ACF | Yes/No | Text | Proper | States if the road direction in the delivered file from AGISO was reversed to match the Department log direction (Yes or No).

AH_Rev_ACF

Yes/No

Text

Proper

States if the road direction in the delivered file from AGISO was reversed to match the Department log direction (Yes or No).

AH_ID | 150 | Text |  | Concatenated county x route x section x log_direct x segment number. Unique ID required by FHWA

AH_ID

150

Text

Concatenated county x route x section x log_direct x segment number. Unique ID required by FHWA

AH_RoadID | 150 | Text |  | Concatenated county x route x section x log_direct for Dynamic Segmentation.

AH_RoadID

150

Text

Concatenated county x route x section x log_direct for Dynamic Segmentation.

AH_Signed | 10 | Text | Proper | Manner in which each road is signed for quick retrieval. Interstate = Interstate Highways US = U.S. Highways State = State Highways Local = All other local roadways

AH_Signed

10

Text

Proper

Manner in which each road is signed for quick retrieval.

Interstate = Interstate Highways

US = U.S. Highways State = State Highways Local = All other local

roadways

1federal = maintained by specific federal agencies, e.g. U.S. Forest Service, U.S. Fish and Wildlife Service, U.S. Army Corps of Engineers, National Park Service, etc.

State = interstate highways, US highways, state highways, and any other road maintained by a state government entity

county = road officially accepted into a county road system and maintained as such by a county road department

municipal = road maintained by an incorporated municipality private = any road or driveway not maintained by a public entity

levee road = road constructed atop a regulated levee under the jurisdiction of a local levee district

public = roads receiving some amount of county maintenance for public use, but not accepted as an official county road

2Each RD_DESIGN value is defined in 15 CAR § 280-105, Definitions.

3A county may choose to maintain surface type attributes more detailed than “paved” or “unpaved”. However, the RD_SURFTYP field will at a minimum carry the “paved” or “unpaved” attribute to meet the all public roads linear referencing system requirement.

4log = log direction, i.e. in the direction of increasing log mile values antilog = antilog direction, i.e. in the direction of decreasing log mile values

*Note: The line in this instance is a linear geospatial theme that represents a centerline. Address ranges are typically established for individual centerline segments so address matching may be performed. Whenever practical, street names and address ranges shall conform to the actual situs addresses assigned.

(c) Typographic conventions. The “#” symbol, hyphens, or other punctuations shall not be used in any part of centerline attribute files created with the intent to be incorporated into the ACF program.

(d) Directional prefixes and suffixes.

(1)(A) Centerline files intended for incorporation into the ACF program shall use directional prefixes and suffixes established by the United States Postal Service.

(B) Refer to Appendix A.

(2) The directional prefixes and suffixes shall be uppercase.

(e) Metadata identifier.

(1) Centerline files intended for incorporation into the ACF program shall have a metadata identifier that associates (links) the contributed file to its proper metadata.

(2) Each segment shall have a metadata code assigned at the state level.

(f) Street name.

(1) When primary street names are numbers, the numeral shall be used rather than the actual spelling.

(2) For example, “1” would be used rather than “First”.

(3)(A) Names that are made up of numbers shall also include additional characters such as “th”, “rd”, “st”, or “nd”, e.g., “1st”, “2nd”, “3rd”, etc.

(B) These characters shall be included in the primary street name field.

(4) Street names shall utilize capital and lowercase letters.

(5)(A) Common abbreviations are acceptable in the street name.

(B) These might include, but are not limited to Dr (Doctor) or Jr (Junior).

(C) This will ensure the name fits the field length requirements.

(6)(A) In addition to the rules described above, naming conventions for the primary street names in the ACF should in all cases correspond to the actual situs addresses assigned by the local addressing authority.

(B) These should also be consistent with the naming conventions used in the situs address point data maintained by the local jurisdiction and with the local Master Street Address Guide (MSAG), if applicable.

(g) Street type.

(1) Centerline files created with the intent to be incorporated into the ACF program shall use street abbreviations established by the United States Postal Service.

(2) The street type shall be composed of upper and lowercase characters.

(h) Unique identifier.

(1) Each line segment within the Arkansas Centerline File Program shall have a unique identifier.

(2) The unique identifier shall be assigned at the state level.

 .csB8057D8B{text-align:left;text-indent:0pt;margin:0pt 0pt 0pt 0pt;line-height:1.65} .cs78BBE004{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:bold;font-style:normal;} .cs376EEBC6{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:normal;font-style:normal;} .csED75CD32{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:normal;font-style:normal;text-decoration: underline;} .csC883255E{margin-left:18.1pt} .cs795974DB{width:120.95pt;padding:0pt 0pt 0pt 0pt;border-top:1pt #000000 solid;border-right:1pt #000000 solid;border-bottom:1pt #000000 solid;border-left:1pt #000000 solid} .cs15007DB2{width:52.2pt;padding:0pt 0pt 0pt 0pt;border-top:1pt #000000 solid;border-right:1pt #000000 solid;border-bottom:1pt #000000 solid;border-left:1pt #000000 solid} .cs576C286D{width:57.35pt;padding:0pt 0pt 0pt 0pt;border-top:1pt #000000 solid;border-right:1pt #000000 solid;border-bottom:1pt #000000 solid;border-left:1pt #000000 solid} .csA3EF7C26{width:73.05pt;padding:0pt 0pt 0pt 0pt;border-top:1pt #000000 solid;border-right:1pt #000000 solid;border-bottom:1pt #000000 solid;border-left:1pt #000000 solid} .cs2BA802CC{width:139.3pt;padding:0pt 0pt 0pt 0pt;border-top:1pt #000000 solid;border-right:1pt #000000 solid;border-bottom:1pt #000000 solid;border-left:1pt #000000 solid}   15 CAR &sect; 280-107. Technical practices for creating ACF attributes. (a) The following standards apply to the collection and maintenance of the centerline attributes that are intended for incorporation into the ACF program. (b) Minimum standards for ACF attributes.&nbsp;Table 1  Field NameLengthTypeAlpha CaseDescription  PL_ADD_F&nbsp;Longinteger&nbsp;Primary Left From Address number  PL_ADD_T&nbsp;Longinteger&nbsp;Primary Left To Address number  PR_ADD_F&nbsp;Long integer&nbsp;Primary Right From Address number  PR_ADD_T&nbsp;Longinteger&nbsp;Primary Right To Address number  PRE_DIR2TextUpperPrimary Directional Prefix  PRE_TYPE4TextProperPrimary Prefix Street Type  PSTR_NAM72TextProperPrimary Street Name  PSTR_TYPE4TextProperPrimary Suffix Street Type  PSUF_DIR2TextUpperPrimary Directional Suffix  PSTR_FULNAM255TextProperStores the complete primary street name  CITY_L30TextProperStores the USPS preferred last line city name  CITY_R30TextProperStores the USPS preferred last line city name  COMM_L30TextProperStores the e9-1-1jurisdictional community  COMM_R30TextProperStores the e9-1-1jurisdictional community  CN_R_FIPS3Text&nbsp;County FIPS code Right  CN_L_FIPS3Text&nbsp;County FIPS code Left  STATE_L2TextUpperState Left  STATE_R2TextUpperState Right  ZIP5_L5Text&nbsp;Zip Code Left  ZIP5_R5Text&nbsp;Zip Code Left Right  UNIQUE_ID&nbsp;Longinteger&nbsp;Unique Identifier  META _ID20Text&nbsp;Metadata Identifier  ALTERNATE 1&nbsp;&nbsp;&nbsp;&nbsp;  A1_LFADD&nbsp;Longinteger&nbsp;Alternative 1 Left From Address number  A1_LTADD&nbsp;Longinteger&nbsp;Alternative 1 Left To Address number  A1_RFADD&nbsp;Longinteger&nbsp;Alternative 1 Right From Address number  A1_RTADD&nbsp;Longinteger&nbsp;Alternative 1 Right To Address number  A1_PRTYP4TextProperAlternative 1 Street PrefixType  A1_STR72TextProperAlternative 1 Street Name  A1_DRPR2TextUpperAlternative 1 Directional Prefix  A1_STYP4TextProperAlternative 1 Street Type  A1_DRSF2TextUpperAlternative 1 Directional Suffix  A1_FULNAM255TextProperAlternative 1 complete streetname  ALTERNATE 2&nbsp;&nbsp;&nbsp;&nbsp;  A2_LFADD&nbsp;Longinteger&nbsp;Alternative 2 Left From Address number  A2_LTADD&nbsp;Longinteger&nbsp;Alternative 2 Left To Address number  A2_RFADD&nbsp;Longinteger&nbsp;Alternative 2 Right From Address number  A2_RTADD&nbsp;Longinteger&nbsp;Alternative 2 Right To Address number  A2_PRTYP4TextProperAlternative 2 Street PrefixType  A2_STR72TextProperAlternative 2 Street Name  A2_DRPR2TextUpperAlternative 2 Directional Prefix  A2_STYP4TextProperAlternative 2 Street Type  A2_DRSF2TextUpperAlternative 2 Directional Suffix  A2_FULNAM255TextProperAlternative 2 complete streetname  ALTERNATE 3&nbsp;&nbsp;&nbsp;&nbsp;  A3_LFADD&nbsp;Longinteger&nbsp;Alternative 3 Left From Address number  A3_LTADD&nbsp;Longinteger&nbsp;Alternative 3 Left ToAddress number  A3_RFADD&nbsp;Longinteger&nbsp;Alternative 3 Right From Address number  A3_RTADD&nbsp;Longinteger&nbsp;Alternative 3 Right To Address number  A3_PRTYP4TextProperAlternative 3 Street PrefixType  A3_STR72TextProperAlternative 3 Street Name  A3_DRPR2TextUpperAlternative 3 Directional Prefix  A3_STYP4TextProperAlternative 3 Street Type  A3_DRSF2TextUpperAlternative 3 Directional Suffix  A3_FULNAM255TextProperAlternative 2 complete streetname  RD_CLASS125TextUpperThe entity by or through which a road is maintained. Acceptable values are &ldquo;federal&rdquo;, &ldquo;state&rdquo;, &ldquo;county&rdquo;, &ldquo;municipal&rdquo;, &ldquo;private&rdquo;,&ldquo;levee road&rdquo;, or &ldquo;public&rdquo;.  RD_DESIGN225TextUpperDesign characteristic of the road. Acceptable values are &ldquo;dual carriageway&rdquo;, &ldquo;single carriageway&rdquo;, &ldquo;traffic circle&rdquo;, &ldquo;connector segment&rdquo;, &ldquo;grade- separated ramp&rdquo;, &ldquo;at- grade ramp&rdquo;, &ldquo;frontage road&rdquo;, or &ldquo;highwayfacility&rdquo;  RD_SURFTYP325TextUpperRoad surface type.Recommended values are &lsquo;paved&rsquo; or &lsquo;unpaved&rsquo;.  LOG_DIRECT425TextUpperIndication of whether travel on a dual carriageway road is in the log or antilog direction. Acceptable values are &ldquo;log&rdquo; or &ldquo;antilog&rdquo;.  AH_Dist2Text&nbsp;The number of the Department District in which the road is contained (1 &ndash; 10).  AH_County25Text&nbsp;The Department assigned number of the county in which the road is contained (1 &ndash; 75).  AH_Route100Text&nbsp;The assigned official route number or name based on Department Road Inventory and official local road names.  AH_Section3Text&nbsp;Department assigned section number of each highway and local road.  AH_BLM6Number&nbsp;Department calculated begin log mile of each highway and local road segment.  AH_ELM6Number&nbsp;Department calculated end log mile of each highway and local road segment.  AH_Length6Number&nbsp;Department calculated length of each highway and local road segment.  AH_Seg_Num5Number&nbsp;Calculated segment number based on road direction.  AH_Rev_ACFYes/NoTextProperStates if the road direction in the delivered file from AGISO was reversed to match the Department log direction (Yes or No).  AH_ID150Text&nbsp;Concatenated county x route x section x log_direct x segment number. Unique ID required by FHWA  AH_RoadID150Text&nbsp;Concatenated county x route x section x log_direct for Dynamic Segmentation.  AH_Signed10TextProperManner in which each road is signed for quick retrieval.Interstate = Interstate HighwaysUS = U.S. Highways State = State Highways Local = All other localroadways  1federal = maintained by specific federal agencies, e.g. U.S. Forest Service, U.S. Fish and Wildlife Service, U.S. Army Corps of Engineers, National Park Service, etc.State = interstate highways, US highways, state highways, and any other road maintained by a state government entitycounty = road officially accepted into a county road system and maintained as such by a county road departmentmunicipal = road maintained by an incorporated municipality private = any road or driveway not maintained by a public entitylevee road = road constructed atop a regulated levee under the jurisdiction of a local levee districtpublic = roads receiving some amount of county maintenance for public use, but not accepted as an official county road2Each RD_DESIGN value is defined in 15 CAR &sect; 280-105, Definitions.3A county may choose to maintain surface type attributes more detailed than &ldquo;paved&rdquo; or &ldquo;unpaved&rdquo;. However, the RD_SURFTYP field will at a minimum carry the &ldquo;paved&rdquo; or &ldquo;unpaved&rdquo; attribute to meet the all public roads linear referencing system requirement.4log = log direction, i.e. in the direction of increasing log mile values antilog = antilog direction, i.e. in the direction of decreasing log mile values*Note: The line in this instance is a linear geospatial theme that represents a centerline. Address ranges are typically established for individual centerline segments so address matching may be performed. Whenever practical, street names and address ranges shall conform to the actual situs addresses assigned.&nbsp; (c) Typographic conventions. The &ldquo;#&rdquo; symbol, hyphens, or other punctuations shall not be used in any part of centerline attribute files created with the intent to be incorporated into the ACF program. (d) Directional prefixes and suffixes. (1)(A) Centerline files intended for incorporation into the ACF program shall use directional prefixes and suffixes established by the United States Postal Service.  (B) Refer to Appendix A.  (2) The directional prefixes and suffixes shall be uppercase. (e) Metadata identifier. (1) Centerline files intended for incorporation into the ACF program shall have a metadata identifier that associates (links) the contributed file to its proper metadata.  (2) Each segment shall have a metadata code assigned at the state level. (f) Street name. (1) When primary street names are numbers, the numeral shall be used rather than the actual spelling.  (2) For example, &ldquo;1&rdquo; would be used rather than &ldquo;First&rdquo;.  (3)(A) Names that are made up of numbers shall also include additional characters such as &ldquo;th&rdquo;, &ldquo;rd&rdquo;, &ldquo;st&rdquo;, or &ldquo;nd&rdquo;, e.g., &ldquo;1st&rdquo;, &ldquo;2nd&rdquo;, &ldquo;3rd&rdquo;, etc. &nbsp; (B) These characters shall be included in the primary street name field. (4) Street names shall utilize capital and lowercase letters.  (5)(A) Common abbreviations are acceptable in the street name.  (B) These might include, but are not limited to Dr (Doctor) or Jr (Junior).  (C) This will ensure the name fits the field length requirements. (6)(A) In addition to the rules described above, naming conventions for the primary street names in the ACF should in all cases correspond to the actual situs addresses assigned by the local addressing authority.  (B) These should also be consistent with the naming conventions used in the situs address point data maintained by the local jurisdiction and with the local Master Street Address Guide (MSAG), if applicable. (g) Street type. (1) Centerline files created with the intent to be incorporated into the ACF program shall use street abbreviations established by the United States Postal Service.  (2) The street type shall be composed of upper and lowercase characters. (h) Unique identifier. (1) Each line segment within the Arkansas Centerline File Program shall have a unique identifier.  (2) The unique identifier shall be assigned at the state level.

"ACF" means Arkansas Centerline File.

Arkansas Code § 15-21-504

## 15 CAR § 280-108. Additional considerations



15 CAR § 280-108. Additional considerations.

(a) Updates/maintenance.

(1) A specific entity shall be identified to ensure that the ACF is updated and maintained in a timely manner.

(2) Following spatial or attribute updates and/or modifications performed to the ACF, the data shall be submitted to the entity responsible for performing quality control practices.

(b) Quality control.

(1) Rigorous quality control techniques shall be implemented to ensure the ACF has an acceptable horizontal accuracy and attribute integrity is maintained.

(2) The themes/attributes may be compared to existing spatial data layers/databases of higher quality.

(3) Database management techniques shall be utilized to ensure attribute consistency.

(4) Spatial data themes shall be topologically correct.

(c) Horizontal accuracy.

(1) The National Standard for Spatial Data Accuracy (NSSDA)-part 3 shall be used to perform horizontal accuracy assessments on the ACF in several geographically dispersed areas.

(2) Centerline files created utilizing heads-up digitizing and GNSS techniques shall be tested, utilizing NSSDA-part 3 techniques in various locations.

(3) Digital ortho-rectified photography may also be used to perform horizontal accuracy assessments in a more efficient and economical manner.

(4) This will enable the testing of larger portions of the spatial data theme.

(5) Note. The horizontal accuracy of the digital ortho-rectified photography must be determined prior to utilizing it as a verification of the horizontal accuracy of the ACF.

(d) Metadata.

(1) Centerline files intended for incorporation into the ACF program shall have Federal Geographic Data Committee (FGDC) compliant metadata created for each spatial data file.

(2) Compliant metadata shall be provided with centerline files that are created, updated, or distributed by any parties participating in the ACF program.

(3) The metadata shall be supplied with the ACF anytime it is distributed and/or transferred among participants or other entities responsible for creating, performing quality control on, maintaining, updating, and/or distributing the ACF.

(4) The metadata shall be transferred in an FGDC standard format, i.e., Z39.5, text, or HTML file, and must have successfully passed through an FGDC compliant metadata parser.

(e) ACF program participants.

(1) Those participating in the ACF program shall follow the spatial, attribute, and metadata standards set forth in this part.

(2) Centerline files created prior to the ACF program may be contributed to the program if FGDC compliant metadata is supplied.

(3) If the data is not in compliance with this standard, ACF program participants may standardize the centerline file and/or its attributes and incorporate the centerline file into the ACF program.

(f) Distribution. The ACF shall be distributed digitally via gis.arkansas.gov (Arkansas’s Spatial Data Warehouse) at no cost to private or public users.

 .csB8057D8B{text-align:left;text-indent:0pt;margin:0pt 0pt 0pt 0pt;line-height:1.65} .cs78BBE004{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:bold;font-style:normal;} .cs376EEBC6{color:#000000;background-color:transparent;font-family:Tahoma,Arial;font-size:12pt;font-weight:normal;font-style:normal;}   15 CAR &sect; 280-108. Additional considerations. (a) Updates/maintenance. (1) A specific entity shall be identified to ensure that the ACF is updated and maintained in a timely manner.  (2) Following spatial or attribute updates and/or modifications performed to the ACF, the data shall be submitted to the entity responsible for performing quality control practices. (b) Quality control. (1) Rigorous quality control techniques shall be implemented to ensure the ACF has an acceptable horizontal accuracy and attribute integrity is maintained. (2) The themes/attributes may be compared to existing spatial data layers/databases of higher quality. (3) Database management techniques shall be utilized to ensure attribute consistency. (4) Spatial data themes shall be topologically correct. (c) Horizontal accuracy. (1) The National Standard for Spatial Data Accuracy (NSSDA)-part 3 shall be used to perform horizontal accuracy assessments on the ACF in several geographically dispersed areas.  (2) Centerline files created utilizing heads-up digitizing and GNSS techniques shall be tested, utilizing NSSDA-part 3 techniques in various locations. (3) Digital ortho-rectified photography may also be used to perform horizontal accuracy assessments in a more efficient and economical manner.  (4) This will enable the testing of larger portions of the spatial data theme. (5) Note. The horizontal accuracy of the digital ortho-rectified photography must be determined prior to utilizing it as a verification of the horizontal accuracy of the ACF. (d) Metadata. (1) Centerline files intended for incorporation into the ACF program shall have Federal Geographic Data Committee (FGDC) compliant metadata created for each spatial data file.  (2) Compliant metadata shall be provided with centerline files that are created, updated, or distributed by any parties participating in the ACF program.  (3) The metadata shall be supplied with the ACF anytime it is distributed and/or transferred among participants or other entities responsible for creating, performing quality control on, maintaining, updating, and/or distributing the ACF.  (4) The metadata shall be transferred in an FGDC standard format, i.e., Z39.5, text, or HTML file, and must have successfully passed through an FGDC compliant metadata parser. (e) ACF program participants. (1) Those participating in the ACF program shall follow the spatial, attribute, and metadata standards set forth in this part. (2) Centerline files created prior to the ACF program may be contributed to the program if FGDC compliant metadata is supplied.  (3) If the data is not in compliance with this standard, ACF program participants may standardize the centerline file and/or its attributes and incorporate the centerline file into the ACF program. (f) Distribution. The ACF shall be distributed digitally via gis.arkansas.gov (Arkansas&rsquo;s Spatial Data Warehouse) at no cost to private or public users.

"ACF" means Arkansas Centerline File. "GNSS" means Global Navigation Satellite System.

Arkansas Code § 15-21-504
