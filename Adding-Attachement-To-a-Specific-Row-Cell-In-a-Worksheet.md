# Need to import format_attachment_value
from esp.models import SampleSheet, File
from esp.utils import format_attachment_value

image = '/opt/l7esp/data/project/Screenshot.png'

# create image file
fi =  File.create({ 'uri': os.path.abspath(image), 'name': 'myfile', 'upload': 'true', 'type': 'image/jpeg'})

# get samplesheet/protocol
sample_sheet = SampleSheet('646e7bae-f91b-411b-8c99-ba9efec60958')
protocol = sample_sheet.protocol('DNA Lab: Sample Ingest')

# update sample sheet with image using format_attachment_value
protocol.df.loc[1, 'Ingest File'] = format_attachment_value(fi)

protocol.save()