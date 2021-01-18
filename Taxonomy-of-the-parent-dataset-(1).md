This page contains the columns which are contained inside the larger dataset containing 29.276 million citations. For each column -- the title and a description (as to what is in the column) is given below. Citations which do not have a certain column value are replaced with **null** values. A total of **30 keys** are present in the dataset -- with three new keys added after the post lookup step: `updated_identifier`, `metadata_file`, `conf_score`.

| Title  | Description  |
|---|---|
| id | ID of the page with which it is associated in Wikipedia  |
| Type of citation  | the type of the citation for e.g. cite news, cite web  |
| Page title | title of the page containing the citation  |
| Revision Id | id of the revision of the page |
| Revision Parent Id | parent id of the revision of the page |
| Chapter | chapter from which citation comes from, mainly for books |
| Publisher Name | name of the publisher which published the citation linked |
| Format  | format of the document in which the citation link was presented  |
| Degree  | degree qualification received for the given thesis or dissertation  |
| Title  |  title of the citation |
| URL | url where the citation can be found  |
| Series  | mainly for books which tells the series of the citation linked  |
| Authors  | authors of the citation ID   |
| ID_List  | list of identifiers which describe the citation |
| Encyclopedia | encyclopedia where the citation was linked to |
| Access | the date when the resource linked was fetched to the page |
| Title type | the type of the item which was cited, for e.g. Phd Thesis |
| Sections | sections of the wikipedia page in which the citation was found |
| Date  | date when the article linked to citation was published |
| Publication  | city in which the publication was done for the linked citation |
| Edition | the edition of the publication |
| Pages | a range of pages in the source that supports the citation |
| Volume | for a publication which is published in several volumes |
| Periodical | what periodical the citation linked was published in, mainly for newspapers  |
| Issue  | the citation source is one of a series that is published periodically |
| Chron  | period to which the source is associated  |
| City | city in which the citation source is related to or published |
| Series Number | mainly for shows which depict the season number |
| updated_identifier  | The top three identifiers from the metadata file (if they exist) and if they have a suitable confidence score |
| metadata_file | Metadata file name which is extracted from CrossRef and can be used to get additional data |
| conf_score | Confidence scores associated with the updated identifiers |