Simple Form client_side_validations currently requires simple_form 1.5, so their latest 2.0 branch with support for twitter bootstrap won't work.

You can follow the instructions in https://github.com/plataformatec/simple_form/wiki/Twitter-Bootstrap-integration to configure simple_form for twitter bootstrap, but remove 

`//= require rails.validations.simple_form`

from your applications.js, and replace it with the following code at the end of the application.js file, or in an included javascript file for your application. This makes client side and server side errors all appear the same, twitter bootstrap formatted way.

    ClientSideValidations.formBuilders['SimpleForm::FormBuilder'] = {
      add: function(element, settings, message) {
        if (element.data('valid') !== false) {
          var wrapper = element.closest(settings.wrapper_tag);
          wrapper.parent().addClass(settings.wrapper_error_class);
          var errorElement = $('<' + settings.error_tag + ' class="' + settings.error_class + '">' + message + '</' + settings.error_tag + '>');
          wrapper.append(errorElement);
        } else {
          element.parent().find(settings.error_tag + '.' + settings.error_class).text(message);
        }
      },
      remove: function(element, settings) {
        var wrapper = element.closest(settings.wrapper_tag + '.' + settings.wrapper_error_class);
        wrapper.removeClass(settings.wrapper_error_class);
        var errorElement = wrapper.find(settings.error_tag + '.' + settings.error_class);
        errorElement.remove();
      }
    };


