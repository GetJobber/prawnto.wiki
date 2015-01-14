# Usage

## First Learn Prawn DSL

First of all, this is a wrapper to allow you to use the prawn language to generate PDFs. You will need to read about prawn specifically from [the original Prawn wiki](https://github.com/prawnpdf/prawn/wiki).

---

## Next make a PDF template

With 0.2.0+ 'pdf' is still passed in as a variable so your old templates will continue to work.

`<action name>.pdf.prawn`

**sample.pdf.prawn**
```ruby
text "Hello World!"
pdf.text "Legacy method works!"
text "Instance variables work! @x = #{@x}"
text "Helper methods work! #{some_helper}"
```

---

## Finally render the template

### As View in Controller

Simply create additional views that end with <code>.pdf.prawn</code> and rails will use the Prawnto template handler to render it properly. The beta has combined the regular <code>.prawn</code> and <code>.prawn_dsl</code> extensions. Now you won't get tired of typing <code>pdf.method</code>, but instance variables get used. There are a number of options available which are detailed in the wiki (or will be soon).

### As a Downloadable File from a Controller
You can specify a filename and that that the pdf should not be inline:

```ruby
   class InvoicesController
      def show
        respond_to do |format|
          format.pdf do
            format.pdf { prawnto filename: "Invoice #{@invoice.number}", :inline => false }
          end
        end
      end
    end
```

Since Rails calls render on the show view (in this case) by default the controller will initiate a file download.  If you want to specify the view differently you could do the following which will use the invoices/show view instead of other/show:

```ruby
   def OtherController < ApplicationController
      def show
       prawnto inline: false, filename: "Invoice #{@invoice.number}" 
       render "invoices/show.pdf"
      end
    end
```

### As Attachment to Email

You can render PDF's as an attachment to an email very simply with Prawnto.
  
```ruby
  class PdfEmailer < ActionMailer::Base
    default from: "from@example.com"

    def email_with_attachment
      @var1 = 1
      attachments["hello_world.pdf"] = render("test/default_render", :format => :pdf)
      mail :subject => "Hello", :to => "test@test.com" do |format|
        format.text
      end
    end
  end
```

If you need something more complicated, you may want to consider using the <code>Prawnto::Render.to_string</code> method listed next to create your attachment content.

**Gotcha:** Something odd happens to the default format handling. You have to include the format block at the bottom, and specify the text, html, etc formats you want included on the body.

### From Model (or anywhere else)

<b> Very Experimental!!</b>

Sometimes you need to be able to render a PDF from anywhere (Background process saving to the File, combining PDFs, etc), but you still want access to your helpers. This feature instantiates the most basic controller, and renders the template to a string for you to use. (more info coming to wiki soon)

```ruby
  class SuperModel
    ...
    def to_pdf
      @x = 1
      Prawnto::ModelRenderer.to_string "test/default_render.pdf", self
    end
  end
```

**Gotcha:** Rails isn't always using the correct formatting. If you're having troubles, add the <code>.pdf</code> to the end of the requested template.