django:
动态的视图
  (r'^gettime/(\d+)/$', gettime)
  def gettime(request,interval_time):
      nowtime = datetime.datetime.now() + datetime.timedelta(hours=int(gettime))
      return HttpResponse("current time is %s" % nowtime)
python datetime提取时间参数：
    zx = datetime.datetime.now()
    zx.strftime('%Y-%m-%d %H:%M:%S')
将站点统一到一个app文件内：
    url(r'^admin/', include(admin.site.urls)),
    url(r'^api/',include('app01,urls')),