p8105_hw1_yourUNI
================
你的名字

## Problem 1

这一题我们要使用 `moderndive` 包里的 `early_january_weather` 数据集。  
我们先看看数据的基本情况。

## Problem 1

这一题我们要使用 `moderndive` 包里的 `early_january_weather` 数据集。  
我们先看看数据的基本情况。

``` r
# 加载数据（这个数据内置在 moderndive 包中）
data("early_january_weather")

# 用 head() 查看前几行，确认数据内容
head(early_january_weather)
```

    ## # A tibble: 6 × 15
    ##   origin  year month   day  hour  temp  dewp humid wind_dir wind_speed wind_gust
    ##   <chr>  <int> <int> <int> <int> <dbl> <dbl> <dbl>    <dbl>      <dbl>     <dbl>
    ## 1 EWR     2013     1     1     1  39.0  26.1  59.4      270      10.4         NA
    ## 2 EWR     2013     1     1     2  39.0  27.0  61.6      250       8.06        NA
    ## 3 EWR     2013     1     1     3  39.0  28.0  64.4      240      11.5         NA
    ## 4 EWR     2013     1     1     4  39.9  28.0  62.2      250      12.7         NA
    ## 5 EWR     2013     1     1     5  39.0  28.0  64.4      260      12.7         NA
    ## 6 EWR     2013     1     1     6  37.9  28.0  67.2      240      11.5         NA
    ## # ℹ 4 more variables: precip <dbl>, pressure <dbl>, visib <dbl>,
    ## #   time_hour <dttm>

这个数据包含 358 行、15 列。  
变量包括：origin, year, month, day, hour, temp, dewp, humid …  
平均温度是 39.6 °F。

``` r

``` r
# 用 ggplot 画图：时间为 x 轴、温度为 y 轴、颜色代表湿度
ggplot(early_january_weather, aes(x = time_hour, y = temp, color = humid)) +
  geom_point(alpha = 0.7) +
  labs(
    title = "Hourly temperature vs. time (colored by humidity)",
    x = "Time (hour)",
    y = "Temperature (°F)",
    color = "Humidity"
  ) +
  theme_minimal()
```

<img src="hw1cz_files/figure-gfm/plot-temp-time-1.png" style="display: block; margin: auto;" />

``` r
# 把上面的图保存到本地文件
ggsave("temp_vs_time.png", width = 7, height = 4, dpi = 300)
```

**图形解读：**  
可以看到温度随时间呈现明显的日周期变化：夜间温度低、白天温度高。  
颜色代表湿度，颜色越深说明湿度越高，通常湿度高的时段对应较低温度。

------------------------------------------------------------------------

## 🧠 三、你可能注意到的几个细节

| 细节 | 解释 |
|----|----|
| 不写 ```` ```markdown ```` | Markdown 是默认格式，直接写文字就行。 |
| 每个代码块都必须 **有开头和结尾的反引号** | 否则 knit 会报错 “chunk not closed”。 |
| ```` ```r ```` 是错的 | R Markdown 代码块要写成 ```` ```{r 块名} ````。 |
| 空行要保留 | 让 R Markdown 正确识别段落分隔。 |

------------------------------------------------------------------------

## ✅ 四、改完之后的视觉效果（RStudio中）

- 每个代码块区域是灰色背景；
- 普通文字是白色；
- 每个代码块右上角会有绿色 ▶️ 按钮；
- 整体结构大概如下：
