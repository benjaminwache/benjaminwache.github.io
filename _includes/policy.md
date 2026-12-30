<h2 id="policy" style="margin: 2px 0px 15px;">Policy Research</h2>

<div class="policy">
  <ol class="bibliography">
    {% for link in site.data.policy.main %}
    <li>
      <div class="pub-row">
        <div class="col-sm-3 pub-row-image">
          {% if link.image %}
            <img src="{{ link.image }}" class="teaser img-fluid z-depth-1 custom-image-size" style="object-fit: cover;">
          {% else %}
            <div style="width:300px;"></div>
          {% endif %}
          {% if link.conference_short %} 
            <abbr class="badge">{{ link.conference_short }}</abbr>
          {% endif %}
        </div>
        <div class="col-sm-9 pub-row-text">
          <div class="title" style="font-weight: bold;">
            {% if link.title_en %}
              {{ link.title_en }}
            {% else %}
              {{ link.title_nl }}
            {% endif %}
          </div>
          <div class="author">
            {% assign coauthors = "" %}
            {% assign solo_author = true %}
            {% assign coauthor_count = 0 %}
            {% assign total_coauthors = 0 %}
            
            {% for author in link.authors %}
              {% if author.name != "Benjamin Wache" %}
                {% assign total_coauthors = total_coauthors | plus: 1 %}
              {% endif %}
            {% endfor %}
            
            {% for author in link.authors %}
              {% if author.name != "Benjamin Wache" %}
                {% assign solo_author = false %}
                {% assign coauthor_count = coauthor_count | plus: 1 %}
                
                {% if coauthors != "" %}
                  {% if total_coauthors == 2 %}
                    {% assign coauthors = coauthors | append: " and " %}
                  {% elsif coauthor_count == total_coauthors %}
                    {% assign coauthors = coauthors | append: ", and " %}
                  {% else %}
                    {% assign coauthors = coauthors | append: ", " %}
                  {% endif %}
                {% else %}
                  {% assign coauthors = "with " %}
                {% endif %}
                
                {% if author.url %}
                  {% assign coauthors = coauthors | append: "<a href='" | append: author.url | append: "'>" | append: author.name | append: "</a>" %}
                {% else %}
                  {% assign coauthors = coauthors | append: author.name %}
                {% endif %}
              {% endif %}
            {% endfor %}
            
            {% if solo_author == false %}
              {{ coauthors }}
            {% endif %}
          </div>
          <div class="periodical"><em>{{ link.conference }}</em>
            {% if link.date %}
              <div class="date"><em>Published:</em> {{ link.date | date: "%B %d, %Y" }}</div>
            {% endif %}
          </div>
          <div class="links">
            {% if link.pdf %}
              <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Paper</a>
            {% endif %}
            {% if link.code %}
              <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Code</a>
            {% endif %}
            {% if link.page %}
              <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Paper</a>
            {% endif %}
            {% if link.page_nl %}
              <a href="{{ link.page_nl }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Dutch Version</a>
            {% endif %}
            {% if link.bibtex %}
              <a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">BibTex</a>
            {% endif %}
            {% if link.notes %} 
              <strong> <i style="color:#e74d3c">{{ link.notes }}</i></strong>
            {% endif %}
            {% if link.others %} 
              {{ link.others }}
            {% endif %}
          </div>
        </div>
      </div>
    </li>
    <br>
    {% endfor %}
  </ol>
</div>