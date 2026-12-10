---
layout: default
title: DSC workshop lesson plans 
nav_order: 1
---

<img src="images/dsc-logo.png" style="float:right;width:180px;" alt="DSC Logo">

# DSC Workshop Lesson Plans

Check out our full list of [**upcoming scheduled workshops**](https://libcal.uvic.ca/calendar/dsc?cid=7692&t=g&d=0000-00-00&cal=7692&inc=0){:target="_blank"}! If you have any questions about our workshops or are an instructor wanting to have us run one of our workshops in connection with your course, feel free to [send us an email](mailto:rmccue@uvic.ca?Subject=Workshop%20Request){:target="_blank"}. If you would like to be kept up to date with DSC announcements, including new workshops, you can sign up for our [low-volume email list here](https://e1.envoke.com/ext/pages/7ca0996db17fcc4be7f60392f6790490){:target="_blank"}.

Below are self-drected workshops that the DSC has made available for anyone in the world to use free of charge!  

<div id="dsc-workshop-filter-widget" class="dsc-filter-box">
  <label for="dsc-workshop-search-input" class="dsc-filter-label">Filter workshops by keyword:</label>
  <div class="dsc-search-input-group">
    <input type="search" id="dsc-workshop-search-input" class="dsc-search-input" placeholder="e.g., spreadsheet, Python, Canva..." autocomplete="off" spellcheck="false" />
    <button type="button" id="dsc-clear-button" class="dsc-clear-btn" aria-label="Clear filter search">Clear</button>
  </div>
  <div id="dsc-search-status" class="dsc-search-status" aria-live="polite"></div>
</div>
<style>
.dsc-filter-box { box-sizing: border-box; padding: 0.85rem 1rem; background-color: #ffffff; border: 1px solid #d1d5da; border-radius: 6px; font-family: inherit; margin: 0.5rem 0 1rem 0; }
.dsc-filter-label { display: block; font-weight: 600; margin-bottom: 0.45rem; font-size: 0.92rem; color: #24292e; }
.dsc-search-input-group { display: flex; gap: 0.4rem; align-items: center; }
.dsc-search-input { flex: 1; padding: 0.5rem 0.65rem; font-size: 0.95rem; border: 1px solid #c8ccd0; border-radius: 4px; outline: none; background: #ffffff; box-sizing: border-box; }
.dsc-search-input:focus { border-color: #0366d6; box-shadow: 0 0 0 3px rgba(3, 102, 214, 0.2); }
.dsc-clear-btn { padding: 0.5rem 0.8rem; font-size: 0.88rem; border: 1px solid #d1d5da; border-radius: 4px; background: #f6f8fa; cursor: pointer; color: #444d56; white-space: nowrap; }
.dsc-clear-btn:hover { background-color: #e1e4e8; color: #24292e; }
.dsc-search-status { margin-top: 0.5rem; font-size: 0.85rem; color: #586069; min-height: 1.1rem; }
.dsc-reset-link { color: #0366d6; text-decoration: underline; cursor: pointer; }
.dsc-item-hidden { display: none !important; }
blockquote.dsc-has-filter::after { content: ""; display: table; clear: both; }
blockquote.dsc-has-filter h2 { width: 100%; clear: both; margin-top: 0.2rem !important; margin-bottom: 0.75rem !important; }
@media (min-width: 768px) {
  blockquote.dsc-has-filter #dsc-workshop-filter-widget { float: right; width: 48%; margin: 0 0 0.5rem 2%; }
  blockquote.dsc-has-filter ul { float: left; width: 48%; margin: 0 2% 0.5rem 0 !important; padding-left: 1.25rem !important; box-sizing: border-box; }
}
@media (max-width: 767px) {
  blockquote.dsc-has-filter #dsc-workshop-filter-widget { float: none; width: 100%; margin: 1rem 0 0.5rem 0; }
  blockquote.dsc-has-filter ul { float: none; width: 100%; }
}
blockquote.dsc-is-filtering { border-left: none !important; background: transparent !important; padding: 0 !important; margin: 1rem 0 !important; }
blockquote.dsc-is-filtering h2, blockquote.dsc-is-filtering ul { display: none !important; }
blockquote.dsc-is-filtering #dsc-workshop-filter-widget { float: none !important; width: 100% !important; margin: 0 0 1rem 0 !important; }
</style>
<script>
(function() {
  var SYNONYMS = {
    'xls': 'spreadsheet data sheets excel',
    'excel': 'spreadsheet data sheets xls',
    'rstud': 'statistics stats r rstudio data',
    'rvis': 'charts graphics visualization r rstudio ggplot',
    'rintr': 'advanced stats programming r rstudio',
    'nvivo': 'qualitative coding text analysis',
    'qualcoder': 'qualitative coding python open source',
    'tag': 'qualitative coding text analysis open source taguette',
    'qgis': 'gis maps spatial geographic spatial-data raster vector',
    'html': 'web coding web-design development frontend website css',
    'photopea': 'photoshop image-editing raster graphics',
    'gimp': 'photoshop image-editing raster graphics open source',
    'fusion360': 'cad 3d-printing fabrication modeling autodesk',
    'blender': '3d modeling animation graphics',
    'ard': 'microcontroller electronics physical computing hardware arduino',
    'iot': 'hardware internet smart electronics sensor arduino',
    'raspi': 'linux computer single-board hardware raspberry pi',
    'gen-ai': 'artificial intelligence ai llm chatgpt prompt',
    'genai': 'artificial intelligence ai llm chatgpt prompt',
    'vibe-code': 'programming coding apps software ai development python'
  };
  function initFilter() {
    var widget = document.getElementById('dsc-workshop-filter-widget');
    var input = document.getElementById('dsc-workshop-search-input');
    var clearBtn = document.getElementById('dsc-clear-button');
    var status = document.getElementById('dsc-search-status');
    if (!widget || !input || !clearBtn || !status) return;
    var blockquote = document.querySelector('blockquote');
    var hrAfterBlockquote = null;
    if (blockquote) {
      var h2InBlockquote = blockquote.querySelector('h2');
      if (h2InBlockquote) {
        h2InBlockquote.insertAdjacentElement('afterend', widget);
        blockquote.classList.add('dsc-has-filter');
      }
      var next = blockquote.nextElementSibling;
      while (next && next.tagName.toLowerCase() !== 'h2') {
        if (next.tagName.toLowerCase() === 'hr') { hrAfterBlockquote = next; break; }
        next = next.nextElementSibling;
      }
    }
    var allH2s = Array.from(document.querySelectorAll('h2')).filter(function(h2) {
      return !h2.closest('blockquote') && h2.textContent.toLowerCase().indexOf('jump') === -1;
    });
    var categoryPairs = [];
    allH2s.forEach(function(h2) {
      var sibling = h2.nextElementSibling;
      var uls = [];
      while (sibling && sibling.tagName.toLowerCase() !== 'h2') {
        if (sibling.tagName.toLowerCase() === 'ul') { uls.push(sibling); }
        sibling = sibling.nextElementSibling;
      }
      var items = [];
      uls.forEach(function(ul) {
        Array.from(ul.querySelectorAll('li')).forEach(function(li) {
          var text = li.textContent.toLowerCase();
          var links = Array.from(li.querySelectorAll('a')).map(function(a) { return (a.getAttribute('href') || '').toLowerCase(); }).join(' ');
          var dataKeywords = (li.getAttribute('data-keywords') || '').toLowerCase();
          var synonymKeywords = '';
          for (var key in SYNONYMS) {
            if (links.indexOf(key) !== -1 || text.indexOf(key) !== -1) { synonymKeywords += ' ' + SYNONYMS[key]; }
          }
          var searchIndex = text + ' ' + links + ' ' + dataKeywords + ' ' + synonymKeywords + ' ' + h2.textContent.toLowerCase();
          items.push({ element: li, index: searchIndex });
        });
      });
      if (items.length > 0) { categoryPairs.push({ h2: h2, uls: uls, items: items }); }
    });
    var totalWorkshops = categoryPairs.reduce(function(acc, cat) { return acc + cat.items.length; }, 0);
    function escapeHtml(str) {
      return str.replace(/[&<>"']/g, function(m) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[m]; });
    }
    function runFilter() {
      var query = input.value.trim().toLowerCase();
      var tokens = query.split(/\s+/).filter(Boolean);
      if (tokens.length > 0) {
        if (blockquote) blockquote.classList.add('dsc-is-filtering');
        if (hrAfterBlockquote) hrAfterBlockquote.classList.add('dsc-item-hidden');
      } else {
        if (blockquote) blockquote.classList.remove('dsc-is-filtering');
        if (hrAfterBlockquote) hrAfterBlockquote.classList.remove('dsc-item-hidden');
      }
      var totalMatches = 0;
      categoryPairs.forEach(function(category) {
        var categoryMatchCount = 0;
        category.items.forEach(function(item) {
          var matches = tokens.every(function(t) { return item.index.indexOf(t) !== -1; });
          if (matches) { item.element.classList.remove('dsc-item-hidden'); categoryMatchCount++; totalMatches++; }
          else { item.element.classList.add('dsc-item-hidden'); }
        });
        if (categoryMatchCount === 0 && tokens.length > 0) {
          category.h2.classList.add('dsc-item-hidden');
          category.uls.forEach(function(ul) { ul.classList.add('dsc-item-hidden'); });
        } else {
          category.h2.classList.remove('dsc-item-hidden');
          category.uls.forEach(function(ul) { ul.classList.remove('dsc-item-hidden'); });
        }
      });
      if (tokens.length === 0) {
        status.textContent = 'Showing all ' + totalWorkshops + ' workshops.';
      } else if (totalMatches === 0) {
        status.innerHTML = 'No workshops matched "<strong>' + escapeHtml(query) + '</strong>". <span class="dsc-reset-link" role="button" tabindex="0">Reset search</span>';
        var resetLink = status.querySelector('.dsc-reset-link');
        if (resetLink) {
          resetLink.addEventListener('click', resetFilter);
          resetLink.addEventListener('keydown', function(e) { if (e.key === 'Enter' || e.key === ' ') resetFilter(); });
        }
      } else {
        var noun = totalMatches === 1 ? 'workshop' : 'workshops';
        status.textContent = 'Showing ' + totalMatches + ' matching ' + noun + '.';
      }
      try {
        var url = new URL(window.location.href);
        if (tokens.length > 0) { url.searchParams.set('q', query); } else { url.searchParams.delete('q'); }
        window.history.replaceState({}, '', url.toString());
      } catch (err) {}
    }
    function resetFilter() { input.value = ''; runFilter(); input.focus(); }
    input.addEventListener('input', runFilter);
    input.addEventListener('search', runFilter);
    clearBtn.addEventListener('click', resetFilter);
    try {
      var initialQuery = new URLSearchParams(window.location.search).get('q');
      if (initialQuery) { input.value = initialQuery; }
    } catch (e) {}
    runFilter();
  }
  if (document.readyState === 'loading') { document.addEventListener('DOMContentLoaded', initFilter); } else { initFilter(); }
})();
</script>

> ## Jump to a workshop category:
> - [Data analysis, visualization, mapping & GIS](#data)
> - [Design & media production](#design)
> - [AI workshop pathway](#ai)
> - [Fabrication and electronics](#fabrication)
> - [Research and data literacy skills](#research)
> - [Archived workshops](#archived)

## <a id="data"></a>Data analysis, visualization, mapping & GIS
- [Data analysis with Excel](https://lib.uvic.ca/xls){:target="_blank"}
- [RStudio summary statistics introduction](https://lib.uvic.ca/rstud){:target="_blank"} 
- [RStudio data manipulation & visualization introduction](https://lib.uvic.ca/rvis){:target="_blank"} 
- [RStudio data analysis intermediate](https://lib.uvic.ca/rintr){:target="_blank"}
- [Data visualization & narrative maps](https://lib.uvic.ca/dvis){:target="_blank"} - Introduction
- [Intro to QGIS map print layout](https://uviclibraries.github.io/qgis-printlayout){:target="_blank"} 
- [Intro to QGIS with raster data](https://uviclibraries.github.io/qgis-raster){:target="_blank"}
- [Intro to QGIS with vector data](https://uviclibraries.github.io/qgis-vector){:target="_blank"}
- [Edit vector data with QGIS](https://uviclibraries.github.io/qgis-editvector){:target="_blank"}
- [Infographics with Canva](https://lib.uvic.ca/ig){:target="_blank"}
- [Qualitative data analysis & coding with NVivo](https://lib.uvic.ca/nvivo){:target="_blank"}
- [Qualitative data analysis & coding with NVivo](https://lib.uvic.ca/nvadv){:target="_blank"} - Advanced
- [Qualitative data analysis & coding with QualCoder](https://uviclibraries.github.io/qualcoder/){:target="_blank"}
- [Qualitative coding with Taguette](https://lib.uvic.ca/tag){:target="_blank"}
- [Tidy data](https://lib.uvic.ca/tidy){:target="_blank"}

## <a id="design"></a>Design & media production
- [3D scanning with your phone & KIRI Engine](https://lib.uvic.ca/kiri){:target="_blank"}
- [Academic posters with Canva](https://lib.uvic.ca/apc){:target="_blank"}
- [Build a basic AI-free website from scratch: an introduction to HTML and CSS](https://lib.uvic.ca/html){:target="_blank"}
- [Creating 360 tours & narrative maps](https://lib.uvic.ca/vr360){:target="_blank"}
- [Design & layout with Canva](https://lib.uvic.ca/dl){:target="_blank"} - Introduction
- [Death by PowerPoint](https://lib.uvic.ca/ppt-death){:target="_blank"} (Creating persuasive & engaging presentations)
- [Image editing with Photopea](https://uviclibraries.github.io/image-editing-photopea/){:target="_blank"} (a free Adobe Photoshop alternative)
- [Choose your own adventure stories, games & guided interviews with Twine](https://lib.uvic.ca/tw){:target="_blank"}
- [Personal websites with WordPress](https://lib.uvic.ca/wp){:target="_blank"}
- [Photography with your smartphone](https://lib.uvic.ca/spp){:target="_blank"}
- [Introduction to podcasting with Audacity](https://lib.uvic.ca/pod){:target="_blank"}
- [Sketchnoting: doodle your way to better grades](https://lib.uvic.ca/skn){:target="_blank"}
- [Video editing with iMovie or Windows Clipchamp](https://lib.uvic.ca/vid){:target="_blank"} (Win, Mac)
- [Zine making](https://lib.uvic.ca/zines){:target="_blank"}

## <a id="ai"></a>AI workshops ([link to AI pathway](https://lib.uvic.ca/genai-pathway){:target="_blank"})
- [GenAI: introduction & prompt design](https://lib.uvic.ca/gen-ai){:target="_blank"} (_Introduction_)
- [AI: tools for literature reviews](https://lib.uvic.ca/ai-lit-search){:target="_blank"} (_Introduction_)
- [Is your smart phone listening to you? How to stop Big Tech from tracking you online](https://lib.uvic.ca/priv-sec){:target="_blank"} (_Introduction_)
- [Transcription with free AI tools](https://lib.uvic.ca/transcription){:target="_blank"} (_Intermediate_)
- [GenAI: Gemini Notebook a personal tool for research & productivity](https://lib.uvic.ca/genai-notebooklm){:target="_blank"} (_Intermediate_)
- [From ideas to apps: create apps & learning games with generative AI](https://lib.uvic.ca/vibe-code-intro){:target="_blank"} (_Intermediate_)
- [GenAI: research tools](https://lib.uvic.ca/genai-research-adv){:target="_blank"} (_Advanced_)
- Create local apps for research using GenAI vibe coding techniques (_Advanced_) - COMING SPRING 2027

## <a id="fabrication"></a>Fabrication and electronics
- [3D design & print](https://lib.uvic.ca/3d){:target="_blank"} - Introduction
- [Design for laser cutting](https://lib.uvic.ca/lasdes){:target="_blank"}
- [Electronics with Arduino](https://lib.uvic.ca/ard){:target="_blank"}
- [Internet of things with Arduino](https://lib.uvic.ca/iot){:target="_blank"}
- [Digital design for laser cutting woodblock prints](https://lib.uvic.ca/woodblock){:target="_blank"}
- [Lasting impressions: East Asian seal art across time and media 2](https://lib.uvic.ca/seals){:target="_blank"}
- [Modelling in Blender](https://lib.uvic.ca/blender){:target="_blank"}
- [Resurrect your laptop with Linux](https://lib.uvic.ca/linux){:target="_blank"}

## <a id="research"></a>Research and data literacy skills
- [Creating & teaching active learning workshops](https://lib.uvic.ca/alw){:target="_blank"}
- [Data management planning](https://lib.uvic.ca/dmp){:target="_blank"}
- Knowledge mobilization skills (can be requested as in-class workshop) 

## <a id="archived"></a>Archived workshops
The following workshops are not being regularly scheduled, and may require updating to reflect updated software interfaces. That said, we are making them available as they may contain helpful information for some people.
- [3D design with Autodesk Fusion](https://lib.uvic.ca/fusion360){:target="_blank"} - Intermediate (needs UPDATING)
- [Audio recording for language revitalization games](https://lib.uvic.ca/audio-rev){:target="_blank"} (updated 2026-09-01)
- [DataFrames in Pandas](https://uviclibraries.github.io/data-frames/){:target="_blank"} (Python)
- [Data visualization with Tableau](https://lib.uvic.ca/tab){:target="_blank"} - Intermediate (updated 2025-02-16)
- [Data wrangling or cleaning with OpenRefine](https://lib.uvic.ca/or){:target="_blank"}
- [Electronics with Raspberry Pi](https://lib.uvic.ca/raspi){:target="_blank"} (needs UPDATING)
- [Interactive & multimedia website content with H5P](https://lib.uvic.ca/h5p){:target="_blank"}
- [Image editing with Adobe Photoshop](https://uviclibraries.github.io/photoshop/){:target="_blank"}
- [Image editing with GIMP](https://lib.uvic.ca/gimp){:target="_blank"} (an open source Adobe Photoshop alternative)
- [Laser cutting ocean floor contour maps](https://lib.uvic.ca/laser-maps){:target="_blank"}
- [Scientific documents with LaTeX](https://lib.uvic.ca/lt){:target="_blank"}
- [Survey creation with SurveyMonkey](https://lib.uvic.ca/survey){:target="_blank"}
- [Version control with GitHub](https://lib.uvic.ca/github){:target="_blank"} (needs UPDATING)
- [Website user interface design with Figma](https://lib.uvic.ca/figma){:target="_blank"}
