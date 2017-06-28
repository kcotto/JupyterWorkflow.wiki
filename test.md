# Importing a new source into The Drug–Gene Interaction Database (DGIdb)

Importing a new source into DGIdb consists of two main parts: acquiring of the data in a usable format and writing an importer to tell DGIdb about the data. Acquisition of the data can be done in various ways including manual curation or web scraping that produces a TSV file.

Once you have a data file, you can begin writing an importer for the inclusion of the data into DGIdb. For a given source, there are two Ruby scripts that need to be written. Examples of these scripts can be found in the DGIdb repo under `lib/genome/importers/<source_name>`. The first script, named as `<source_name>_row.rb`, describes the row structure of your data file. The second script, usually named as `<source>_tsv_importer.rb` will specify how your data should be included with DGIdb's data structures. Now we walk through how to write the `*row.rb` script. 

## Defining your row structure within the `<source>_row.rb` script


An example of this first script for the TALC resource (`TALC_row.rb`) is given below.

    require 'genome/importers/delimited_row'
    module Genome
     module Importers
      module Talc
       class TalcRow < Genome::Importers::DelimitedRow
        attribute :drug_name
        attribute :gene_target
        attribute :interaction_type, parser: ->(x) { x.downcase }
        attribute :drug_generic_name
        attribute :drug_trade_name, Array, delimiter: ','
        attribute :drug_synonym, Array, delimiter: ','
        attribute :notes

       end
      end
     end
    end

Now we will break down each part of this script. 

Every importer will begin with `require 'genome/importers/delimited_row'` which is known as the subclass Genome::Importers::DelimitedRow. This allows you to use the "attribute" method to tell DGIdb about your data file. Next, each script will have the

    module Genome
     module Importers
      module <Source_name>

Next, one will create a class with attributes that correspond to the headers of your data file. So if our data file has the headers as follows (with spaces in the place of tabs): 

`DrugName Target Interaction_Type DrugName_generic DrugName_trade Drug_synonym Notes`

We will then write a class that looks as follows:

    class TalcRow < Genome::Importers::DelimitedRow
        attribute :drug_name
        attribute :gene_target
        attribute :interaction_type, parser: ->(x) { x.downcase }
        attribute :drug_generic_name
        attribute :drug_trade_name, Array, delimiter: ','
        attribute :drug_synonym, Array, delimiter: ','
        attribute :notes

    end

In general, the "attribute" method will take a value from a column and strip leading and trailing whitespace and use it. However, it can be the case that values will require additional processing, as is the case with `drug_trade_name` and `drug_synonym` in this example which are arrays separated by commas. Additionally, the `interaction_type` in this example has a parser applied to it to make the values from this column lowercase. A parser is simply an anonymous function (lambda). This function will be run on the value of the attribute and its return value will be used instead.

After the creation of this class, the last thing to write for this script are end statements for each of the modules as seen in the last three lines of the full example above. 

It is important to note that both drug names and  gene symbols (especially Entrez gene symbols) should be capitalized. I'd recommend that you put this as a custom parser lambda on your `<Source_name>_Row` class, as in the case of the `interaction_type` but with `upcase` instead of `downcase`. This will allow for the groupers to work properly.

## Telling DGIdb how to import your source with `<source_name>_tsv_importer.rb`

An example of the second script for the TALC resource (`TALC_tsv_importer.rb`) is given below. 

    module Genome
      module Importers
        module Talc
          def self.source_info
            {
                base_url: 'http://www.ncbi.nlm.nih.gov/gene?term=',
                site_url: 'https://www.ncbi.nlm.nih.gov/pubmed/24377743',
                citation: "A tabulated summary of targeted and biologic therapies for non-small-cell lung cancer. Simon GR, Somaiah N. Clin Lung Cancer. 2014 Jan;15(1):21-51. doi: 10.1016/j.cllc.2013.11.009. Epub 2013 Nov 21. PMID: 24377743",
                source_db_version:  '12-May-2016',
                source_type_id: DataModel::SourceType.INTERACTION,
                source_trust_level_id:  DataModel::SourceTrustLevel.EXPERT_CURATED,
                source_db_name: 'TALC',
                full_name: 'Targeted Agents in Lung Cancer (Commentary, 2014)'
            }
          end

          def self.run(tsv_path)
            na_filter = ->(x) { x.upcase == 'N/A' || x.upcase == 'NA' }

            TSVImporter.import tsv_path, TalcRow, source_info do
              interaction known_action_type: 'unknown' do
                attribute :interaction_type, name: 'Interaction Type'

                gene :gene_target, nomenclature: 'Gene Symbol' do
                  name :gene_target, nomenclature: 'Gene Symbol'
                end

                drug :drug_name, nomenclature: 'TALC', primary_name: :drug_name, transform: ->(x) { x.upcase } do
                  name :drug_name, nomenclature: 'Primary Drug Name'
                  name :drug_generic_name, nomenclature: 'Drug Generic Name', unless: na_filter
                  names :drug_trade_name, nomenclature: 'Drug Trade Name', unless: na_filter
                  names :drug_synonym, nomenclature: 'Drug Synonym', unless: na_filter
                end

                attribute :notes, name: 'Notes', unless: na_filter

              end
            end.save!
          end
        end
      end
    end 

Each script will begin with: 

    module Genome
      module Importers
        module <Source_name>

This will be followed by a hash that tells DGIdb about your source. This will look something like this:

      def self.source_info
        {
            base_url: 'http://www.ncbi.nlm.nih.gov/gene?term=',
            site_url: 'https://www.ncbi.nlm.nih.gov/pubmed/24377743',
            citation: "A tabulated summary of targeted and biologic therapies for non-small-cell lung cancer. Simon GR, Somaiah N. Clin Lung Cancer. 2014 Jan;15(1):21-51. doi: 10.1016/j.cllc.2013.11.009. Epub 2013 Nov 21. PMID: 24377743",
            source_db_version:  '12-May-2016',
            source_type_id: DataModel::SourceType.INTERACTION,
            source_trust_level_id:  DataModel::SourceTrustLevel.EXPERT_CURATED,
            source_db_name: 'TALC',
            full_name: 'Targeted Agents in Lung Cancer (Commentary, 2014)'
        }
      end

Next, you will call the "import" method of the TSVImporter utility class and pass it 4 things:
1. The path to the data file
2. The class name of the row class that you made earlier
3. The source info hash you just made
4. A block specifying how to perform the import.

      

        def self.run(tsv_path)
          na_filter = ->(x) { x.upcase == 'N/A' || x.upcase == 'NA' }
          TSVImporter.import tsv_path, TalcRow, source_info do
            interaction known_action_type: 'unknown' do
              attribute :interaction_type, name: 'Interaction Type'

              gene :gene_target, nomenclature: 'Gene Symbol' do
                name :gene_target, nomenclature: 'Gene Symbol'
              end

              drug :drug_name, nomenclature: 'TALC', primary_name: :drug_name, transform: ->(x) { x.upcase } do
                name :drug_name, nomenclature: 'Primary Drug Name'
                name :drug_generic_name, nomenclature: 'Drug Generic Name', unless: na_filter
                names :drug_trade_name, nomenclature: 'Drug Trade Name', unless: na_filter
                names :drug_synonym, nomenclature: 'Drug Synonym', unless: na_filter
              end

              attribute :notes, name: 'Notes', unless: na_filter

            end
          end.save!

The import method allows you to create gene, drug, and interaction claims in DGIdb and add alternate names and metadata attributes to each. These names and attributes correspond to the attributes you created in your `<Source_name>_row.rb` file. The relationships between these entities are expressed using nested blocks. The block will be run once per row of your input file. Based on the example above, the importer will create an interaction claim that contains information about the interaction type, gene, drug, and any additional attributes, based on the largest nest: 

    interaction known_action_type: 'unknown' do
      attribute :interaction_type, name: 'Interaction Type'

      gene :gene_target, nomenclature: 'Gene Symbol' do
        name :gene_target, nomenclature: 'Gene Symbol'
      end

      drug :drug_name, nomenclature: 'TALC', primary_name: :drug_name, transform: ->(x) { x.upcase } do
        name :drug_name, nomenclature: 'Primary Drug Name'
        name :drug_generic_name, nomenclature: 'Drug Generic Name', unless: na_filter
        names :drug_trade_name, nomenclature: 'Drug Trade Name', unless: na_filter
        names :drug_synonym, nomenclature: 'Drug Synonym', unless: na_filter
      end

        attribute :notes, name: 'Notes', unless: na_filter

    end

Additionally, drug claims and gene claims will be created based on the smaller nests within the larger interaction nest. 

After this import block is completed, the last thing to do is to add end statements. It is important to note that the end statement for the `TSVImporter.import` is a `end.save!` statement. If a plain `end` is put here, the importer will not save the information. 

In the TALC example, an `unless: na_filter` has been used for the columns that might be blank within the data file, which is another example of custom parser. 

It is also important to note that an import will not work if there are duplicate claims within the data file. For example, if multiple rows describe an interaction with an identical gene, the import will not succeed.


## Assumptions and Caveats

- As mentioned above, both drug names and  gene symbols (especially Entrez gene symbols) should be capitalized. It is recommended that you put this as a custom parser lambda on your SourceRow class. Alternatively, you can include it as a transform in your importer. This will allow for the groupers to work properly.

- The importer should be put in lib/genome/importers/<source_name> and in the module Genome::Importers::SourceName. It should respond to the method run() and take a single argument (the path to the TSV file).

- During the import process, the importer will look for drugs with a type that appears to be anti-neoplastic and classify them as such. If this source should be entirely classified as anti-neoplastic, you can add the source_db_name of your new source to the list defined in lib/genome/normalizers/drug_claim_types.rb in antineoplastic_source_names.

- Putting genes into categories is still a pretty manual process, there is not any automation to speak of around it. Genes without categories will appear in search results when all categories are selected, but if the user selects any categories specifically they will not be included unless they are given category information.