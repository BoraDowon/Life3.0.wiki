Upgrading pre-Django 1.10-style middleware¶

class django.utils.deprecation.MiddlewareMixin¶
Django provides django.utils.deprecation.MiddlewareMixin to ease creating middleware classes that are compatible with both MIDDLEWARE and the old MIDDLEWARE_CLASSES. All middleware classes included with Django are compatible with both settings.

The mixin provides an __init__() method that accepts an optional get_response argument and stores it in self.get_response.

The __call__() method:

Calls self.process_request(request) (if defined).
Calls self.get_response(request) to get the response from later middleware and the view.
Calls self.process_response(request, response) (if defined).
Returns the response.

![Django Middleware](https://simpleisbetterthancomplex.com/media/2016-07-18-how-to-create-a-custom-django-middleware/middleware.svg)

    from django.http import HttpRequest
    from django.http import HttpResponse

    class SimpleMiddlerware(object):
        def __init__(self, get_response):
            self.get_response = get_response

        def __call__(self, request):
            if request.path == '/login/':
                print('no auth')
            else:
                print(self.process_request(request))
            return self.get_response(request)

        def process_request(self, request: HttpRequest):
            access_token = request.META.get('HTTP_AUTHORIZATION').replace('TOKEN ', '')
            if access_token == '1234':
                return 'Success'
            else:
                return 'Fail'

        def process_view(self, request, view_func, view_args, view_kwargs):
            print('process_view: ', request, view_args, view_func, view_kwargs)
            response = None
            return response

        def process_response(self, request, response):
            print('process_response: ', request.path)
            return response
